# syntax=docker/dockerfile:1

FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Etc/UTC

###############################################################################
# Dependencies
###############################################################################

RUN apt-get update && apt-get install -y \
    git \
    curl \
    wget \
    unzip \
    zip \
    file \
    vim \
    nano \
    sed \
    grep \
    build-essential \
    python3 \
    python3-pip \
    neofetch \
    openssh-server \
    ca-certificates \
    gnupg \
    tree \
    verilator \
    software-properties-common \
    openjdk-17-jdk \
    net-tools \
    cmake \
    zsh \
    g++-aarch64-linux-gnu \
    gcc-aarch64-linux-gnu \
    gradle \
    sudo && \
    rm -rf /var/lib/apt/lists/*


###############################################################################
# Install SBT
###############################################################################

RUN mkdir -p /etc/apt/keyrings && \
    curl -fsSL https://keyserver.ubuntu.com/pks/lookup?op=get\&search=0x99E82A75642AC823 | \
    gpg --dearmor -o /etc/apt/keyrings/sbt.gpg && \
    echo "deb [signed-by=/etc/apt/keyrings/sbt.gpg] https://repo.scala-sbt.org/scalasbt/debian all main" \
    > /etc/apt/sources.list.d/sbt.list && \
    apt-get update && \
    apt-get install -y sbt && \
    rm -rf /var/lib/apt/lists/*

###############################################################################
# Java
###############################################################################

ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV PATH=$JAVA_HOME/bin:$PATH

###############################################################################
# Git configuration
###############################################################################

RUN git config --global url."https://github.com/".insteadOf git@github.com:

###############################################################################
# Workspace
###############################################################################

WORKDIR /opt

###############################################################################
# Clone
###############################################################################

RUN git clone \
    --branch chisel3 \
    https://github.com/erlingrj/lingua-franca.git

WORKDIR /opt/lingua-franca

###############################################################################

#Fix top-level submodule URL

###############################################################################

RUN sed -i  \
    's|git@github.com:erlingrj/reactor-chisel|https://github.com/erlingrj/reactor-chisel.git|g' \
    .gitmodules
    
###############################################################################

#Initialize first-level submodules

###############################################################################

RUN git submodule sync

RUN git submodule update --init

###############################################################################

#Fix fpga-tidbits URL inside reactor-chisel

###############################################################################

RUN git -C core/src/main/resources/lib/chisel/reactor-chisel \
  config -f .gitmodules \
  submodule.fpga-tidbits.url \
  https://github.com/erlingrj/fpga-tidbits.git

###############################################################################

#Initialize fpga-tidbits separately

###############################################################################

RUN git -C core/src/main/resources/lib/chisel/reactor-chisel \
    submodule sync

RUN git -C core/src/main/resources/lib/chisel/reactor-chisel \
    submodule update --init fpga-tidbits

###############################################################################

#Fix nested oh-my-xilinx URL

###############################################################################

RUN git -C core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits \
    config -f .gitmodules \
    submodule.src/main/resources/script/oh-my-xilinx.url \
    https://github.com/maltanar/oh-my-xilinx.git

###############################################################################

#Synchronize all submodule URLs

###############################################################################

RUN git submodule sync --recursive

###############################################################################

#Initialize all remaining nested submodules

###############################################################################

RUN git submodule update --init --recursive

###############################################################################
# Update Scala
###############################################################################

RUN find . \
\( -name "*.kt" -o -name "*.sbt" -o -name "build.sc" \) \
-exec sed -i 's/2\.13\.8/2.13.10/g' {} \;


###############################################################################
# Update Chisel / ChiselTest
#
# The repo declares chisel3/chiseltest in 4 different places, each one
# starting from a different patch version:
#   - ChiselSbtGenerator.kt              -> chisel3 3.5.3 / chiseltest 0.5.1
#   - reactor-chisel/build.sbt           -> chisel3 3.5.3 / chiseltest 0.5.1
#   - reactor-chisel/build.sc (Mill)     -> chisel3 3.5.1 / chiseltest 0.5.1
#   - fpga-tidbits/build.sbt (submodule) -> chisel3 3.5.6 / chiseltest 0.5.6
#
# The original version of this Dockerfile replaced exact values only
# (3.5.3->3.6.0, 0.5.1->0.6.0, and later 3.5.6->3.6.0 for chisel3 alone), but
# never migrated the "chiseltest 0.5.6" in fpga-tidbits/build.sbt. The result:
# fpgatidbits started depending on chisel3 3.6.0 while chiseltest stayed stuck
# at 0.5.6 (which in turn requires chisel3 3.5.6) — exactly the binary
# conflict sbt reports when generating the hardware ("chisel3_2.13:3.6.0 ...
# is selected over 3.5.6 for test" / "chiseltest_2.13:0.5.6 (depends on
# 3.5.6)"), which makes `sbt run` fail and, in cascade, makes the software
# build fail for lack of platform.h / lfFPGA.a (they are never generated).
#
# Using a patch-version regex (3\.5\.[0-9]+ / 0\.5\.[0-9]+) instead of exact
# values guarantees that ALL files end up on the same compatible pair, as per
# the official Chisel line: chisel3 3.6.x <-> chiseltest 0.6.x
# (https://www.chisel-lang.org/docs/appendix/versioning).
###############################################################################

RUN find . \
\( -name "*.kt" -o -name "*.sbt" -o -name "build.sc" \) \
-exec sed -i -E 's/3\.5\.[0-9]+/3.6.0/g; s/0\.5\.[0-9]+/0.6.0/g' {} \;

###############################################################################
# Fix PlatformWrapper.scala
###############################################################################

RUN sed -i \
's/\.asUInt()/\.asUInt/g' \
core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/platform-wrapper/PlatformWrapper.scala

###############################################################################
# Fix AXIPlatformWrapper.scala
#
# The build fails during hardware elaboration with the error:
#   "Attempted to name ZedBoardWrapper.csr: IO[AXILiteExternalIF] with a
#    duplicated name 'csr'. Use suggestName to seed a unique name"
#
# This happens because the internal Wire used for the regfile logic is
# declared as "val csr = Wire(...)" -- the same name as the external IO
# "csr" (extCsrIf.suggestName("csr")). When the concrete wrapper subclass
# (e.g. ZedBoardWrapper) also ends up exposing/observing that name,
# Chisel detects the collision and elaboration fails.
#
# The fix renames the internal Wire from "csr" to "csrSlave" (keeping the
# external IO named "csr"), removing the collision. As a bonus, it also
# replaces the use of "FPGAQueue(...) <> mem(i).writeData" with an
# explicit Module(new FPGAQueue(...)) instance, avoiding ambiguity in the
# generation of the write data queue.
###############################################################################

RUN cat > core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/platform-wrapper/axi/AXIPlatformWrapper.scala <<'EOF'
package fpgatidbits.PlatformWrapper

import chisel3._
import chisel3.util._
import fpgatidbits.dma._
import fpgatidbits.regfile._
import fpgatidbits.axi._
import fpgatidbits.ocm._
import chisel3.experimental.noPrefix

// wrapper for AXI platforms

abstract class AXIPlatformWrapper(p: PlatformWrapperParams,
                                  instFxn: PlatformWrapperParams => GenericAccelerator)
  extends PlatformWrapper(p, instFxn) {

  val csrSlave = Wire(new AXILiteSlaveIF(p.memAddrBits, p.csrDataBits))
  val mem = Wire(Vec(p.numMemPorts, new AXIMasterIF(p.memAddrBits, p.memDataBits, p.memIDBits)))

  // add the actual external interfaces with the correct naming
  val extMemIf = noPrefix {VecInit(Seq.tabulate(p.numMemPorts) {idx => IO(new AXIExternalIF(p.memAddrBits, p.memDataBits, p.memIDBits)).suggestName(s"mem${idx}")}) }
  val extCsrIf = noPrefix {IO(Flipped(new AXILiteExternalIF(p.memAddrBits, p.csrDataBits))).suggestName("csr") }

  // Make the connections between the external and internal AXI interface
  for ((extIf, intIf) <- extMemIf zip mem ) {
    extIf.connect(intIf)
  }
  extCsrIf.connect(csrSlave)



    // memory port adapters and connections
  // TODO use accel numMemPorts and plug unused
  for(i <- 0 until accel.numMemPorts) {
    // instantiate AXI request and response adapters for the mem interface
    val mrp = p.toMemReqParams()
    // read requests
    val readReqAdp = Module(new AXIMemReqAdp(mrp)).io
    readReqAdp.genericReqIn <> accel.io.memPort(i).memRdReq
    readReqAdp.axiReqOut <> mem(i).readAddr
    // read responses
    val readRspAdp = Module(new AXIReadRspAdp(mrp)).io
    readRspAdp.axiReadRspIn <> mem(i).readData
    readRspAdp.genericRspOut <> accel.io.memPort(i).memRdRsp
    // write requests
    val writeReqAdp = Module(new AXIMemReqAdp(mrp)).io
    writeReqAdp.genericReqIn <> accel.io.memPort(i).memWrReq
    // write burst adapter
    val writeBurstAdp = Module(new AXIWriteBurstReqAdapter(
      p.memAddrBits, p.memDataBits, p.memIDBits
    )).io
    writeReqAdp.axiReqOut <> writeBurstAdp.in_writeAddr
    writeBurstAdp.in_writeData.bits.data := accel.io.memPort(i).memWrDat.bits
    // TODO fix this: forces all writes bytelanes valid!
    writeBurstAdp.in_writeData.bits.strb := ~0.U((p.memDataBits/8).W)
    // burst adapter will set this appropriately
    writeBurstAdp.in_writeData.bits.last := false.B
    writeBurstAdp.in_writeData.valid := accel.io.memPort(i).memWrDat.valid
    accel.io.memPort(i).memWrDat.ready := writeBurstAdp.in_writeData.ready
    writeBurstAdp.out_writeAddr <> mem(i).writeAddr
    // add a small write data queue to ensure we can provide both req ready and
    // data ready at the same time (otherwise this is up to the AXI slave)
    val q = Module(new FPGAQueue(new AXIWriteData(p.memDataBits), 2))
    q.io.enq <> writeBurstAdp.out_writeData
    q.io.deq <> mem(i).writeData
//    FPGAQueue(writeBurstAdp.out_writeData, 2) <> mem(i).writeData
    // write responses
    val writeRspAdp = Module(new AXIWriteRspAdp(mrp)).io
    writeRspAdp.axiWriteRspIn <> mem(i).writeResp
    writeRspAdp.genericRspOut <> accel.io.memPort(i).memWrRsp
  }

  // the accelerator may be using fewer memory ports than what the platform
  // exposes; plug the unused ones
  for(i <- accel.numMemPorts until p.numMemPorts) {
    println("Plugging unused memory port " + i.toString)
    mem(i).driveDefaults()
  }

  // AXI regfile read/write logic
  // slow and clumsy, but ctrl/status is not supposed to be performance-
  // critical anyway

  csrSlave.writeAddr.ready := false.B
  csrSlave.writeData.ready := false.B
  csrSlave.writeResp.valid := false.B
  csrSlave.writeResp.bits := 0.U
  csrSlave.readAddr.ready := false.B
  csrSlave.readData.valid := false.B
  csrSlave.readData.bits.data := regFile.extIF.readData.bits
  csrSlave.readData.bits.resp := 0.U

  regFile.extIF.cmd.valid := false.B
  regFile.extIF.cmd.bits.driveDefaults()

  val sRead :: sReadRsp :: sWrite :: sWriteD :: sWriteRsp :: Nil = Enum(5)
  val regState = RegInit(sRead)
  val regModeWrite = RegInit(false.B)
  val regRdReq = RegInit(false.B)
  val regRdAddr = RegInit(0.U(p.memAddrBits.W))
  val regWrReq = RegInit(false.B)
  val regWrAddr = RegInit(0.U(p.memAddrBits.W))
  val regWrData = RegInit(0.U(p.csrDataBits.W))
  // AXI typically uses byte addressing, whereas regFile indices are
  // element indices -- so the AXI addr needs to be divided by #bytes
  // in one element to get the regFile ind
  // Note that this permits reading/writing only the entire width of one
  // register
  val addrDiv = (p.csrDataBits/8).U

  when(!regModeWrite) {
    regFile.extIF.cmd.valid := regRdReq
    regFile.extIF.cmd.bits.read := true.B
    regFile.extIF.cmd.bits.regID := regRdAddr / addrDiv
  } .otherwise {
    regFile.extIF.cmd.valid := regWrReq
    regFile.extIF.cmd.bits.write := true.B
    regFile.extIF.cmd.bits.regID := regWrAddr / addrDiv
    regFile.extIF.cmd.bits.writeData := regWrData
  }

  switch(regState) {
    is(sRead) {
      csrSlave.readAddr.ready := true.B

      when(csrSlave.readAddr.valid) {
        regRdReq := true.B
        regRdAddr := csrSlave.readAddr.bits.addr
        regModeWrite := false.B
        regState := sReadRsp
      }.otherwise {
        regState := sWrite
      }
    }

    is(sReadRsp) {
      println("sReadRsp")
      csrSlave.readData.valid := regFile.extIF.readData.valid
      when (csrSlave.readData.ready & regFile.extIF.readData.valid) {
        regState := sWrite
        regRdReq := false.B
      }
    }

    is(sWrite) {
      csrSlave.writeAddr.ready := true.B

      when(csrSlave.writeAddr.valid) {
        regModeWrite := true.B
        regWrReq := false.B // need to wait until data is here
        regWrAddr := csrSlave.writeAddr.bits.addr
        regState := sWriteD
      } .otherwise {
        regState := sRead
      }
    }

    is(sWriteD) {
      csrSlave.writeData.ready := true.B
      when(csrSlave.writeData.valid) {
        regWrData := csrSlave.writeData.bits.data
        regWrReq := true.B // now we can set the request
        regState := sWriteRsp
      }
    }

    is(sWriteRsp) {
      csrSlave.writeResp.valid := true.B
      when(csrSlave.writeResp.ready) {
        regWrReq := false.B
        regState := sRead
      }
    }
  }
}
EOF

###############################################################################
# PHASE 3 — PlatformWrapper.scala: generic driver fields
#
# Adds platformMainDriverFile / platformDriverExtraFlags to the base class,
# with safe default values (they do not break the ~10 pre-existing wrappers
# that do not override them). This is what lets mainCodesign (below) compile
# the right driver, with the right flags, without any per-board hardcoding.
###############################################################################

RUN python3 << 'PYEOF'
import re
path = 'core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/platform-wrapper/PlatformWrapper.scala'
with open(path) as f:
    content = f.read()
anchor = '  def platformDriverFiles: Seq[String]  // additional files'
patch = anchor + '''

  // Name of the .cpp file inside platformDriverFiles that contains
  // initPlatform/deinitPlatform. By default it is inferred automatically:
  // the first .cpp in the list.
  def platformMainDriverFile: String = platformDriverFiles.find(_.endsWith(".cpp")).getOrElse("")

  // Extra compilation flags for platformMainDriverFile (e.g. "-fpermissive"
  // for legacy 32-bit drivers). Empty by default.
  def platformDriverExtraFlags: Seq[String] = Seq()'''
assert content.count(anchor) == 1, 'anchor not found exactly once'
content = content.replace(anchor, patch, 1)
with open(path, 'w') as f:
    f.write(content)
print('PlatformWrapper.scala patched OK')
PYEOF
###############################################################################
# reactor-chisel/src/main/scala/Main.scala — generic mainCodesign
#
# Replaces the Main.scala of the Chisel orchestrator: the "else" branch (any
# platform other than VerilatedTester) now reads platformMainDriverFile /
# platformDriverExtraFlags from the wrapper instance itself, instead of having
# the driver name hardcoded. The instance is created ONCE, inside the
# by-name block passed to emitVerilog (required: instantiating a Module
# outside the Chisel Builder context fails with "must be inside Builder
# context").
###############################################################################

RUN cat > core/src/main/resources/lib/chisel/reactor-chisel/src/main/scala/Main.scala <<'EOF'
package reactor

import chisel3._
import chisel3.experimental.BundleLiterals._
import chisel3.util._

import scala.sys.process.Process
import java.nio.file.{Files, Paths}
import fpgatidbits.PlatformWrapper.VerilatedTesterWrapper
import fpgatidbits.TidbitsMakeUtils._
import fpgatidbits.PlatformWrapper._
import fpgatidbits.TidbitsMakeUtils

object Settings {
  def writeVerilogToFile(verilog: String, path: String) = {
    import java.io._
    val fname = path
    val f = new File(fname)
    if (!f.exists()) {
      f.getParentFile.mkdirs
      f.createNewFile()
    }
    val writer = new PrintWriter(f)
    writer.write(verilog)
    writer.close()
  }
}
 object ReactorChisel {
   def mainStandalone(mainReactorFunc: () => Reactor, targetDir: String, name: String, globalCfg: GlobalReactorConfig): Unit = {
     println("------------------------------------------------------------------------------------------------------")
     println("Running Chisel compiler to generate verilator project")
     println("------------------------------------------------------------------------------------------------------")

    val chiselArgs = Array("--target-dir", s"$targetDir/tmp")
    val verilog = (new chisel3.stage.ChiselStage).emitVerilog(new StandaloneTopReactor((mainReactorFunc))(globalCfg), chiselArgs)

     val saveLocation = targetDir + "/ReactorChisel.v"
     Settings.writeVerilogToFile(verilog, saveLocation)
     println(s"Wrote the generated verilog to `$saveLocation`")
     // Copy main cpp file for emulation
     resourceCopyBulk("simulator/standalone", targetDir, Seq("main.cpp", "Makefile"))
     println("------------------------------------------------------------------------------------------------------")
     println("Building verilator project")
     println("------------------------------------------------------------------------------------------------------")
     val result = Process("make", new java.io.File(targetDir)).!
   }

   def mainCodesign(platformInstFxn: PlatformInstFxn, mainReactorFunc: () => Reactor, mainReactorSwIOFunc: () => SwIO, targetDir: String, globalConfig: GlobalReactorConfig) = {
     println("------------------------------------------------------------------------------------------------------")
     println("Running Chisel compiler to generate verilator project")
     println("------------------------------------------------------------------------------------------------------")
     val chiselArgs = Array("--target-dir", s"$targetDir")
     var platformWrapperInst: PlatformWrapper = null
     (new chisel3.stage.ChiselStage).emitVerilog({
       platformWrapperInst = platformInstFxn(p => new CodesignTopReactor(p, mainReactorFunc, mainReactorSwIOFunc)(globalConfig), targetDir)
       platformWrapperInst
     }, chiselArgs)
     if (platformInstFxn.equals(TidbitsMakeUtils.platformMap("VerilatedTester"))) {
       resourceCopyBulk("simulator/codesign", targetDir, Seq("main.cpp", "Makefile"))
       println("------------------------------------------------------------------------------------------------------")
       println("Building verilator project")
       println("------------------------------------------------------------------------------------------------------")
       val result = Process("make lib", new java.io.File(targetDir)).!
       println(s"Library produced to $targetDir/lfFPGA.a.")
      } else {
       // Real hardware platform: cross-compile the driver into lfFPGA.a.
       // Driver file and flags are read from the wrapper instance itself
       // (platformMainDriverFile / platformDriverExtraFlags), not hardcoded here.
       println("------------------------------------------------------------------------------------------------------")
       println("Cross-compiling hardware driver for real FPGA platform")
       println("------------------------------------------------------------------------------------------------------")
       val cxx = sys.env.getOrElse("LF_FPGA_CXX", "aarch64-linux-gnu-g++")
       val ar = sys.env.getOrElse("LF_FPGA_AR", "aarch64-linux-gnu-ar")
       val targetDirFile = new java.io.File(targetDir)

       val mainDriverFile = platformWrapperInst.platformMainDriverFile
       val extraFlags = platformWrapperInst.platformDriverExtraFlags
       if (mainDriverFile.isEmpty) {
         throw new RuntimeException("No platformMainDriverFile (.cpp) found in platformDriverFiles for this platform")
       }
       val objFile = mainDriverFile.stripSuffix(".cpp") + ".o"
       println(s"Compiling driver: $mainDriverFile (flags: ${extraFlags.mkString(" ")})")
       val compileResult = Process(
         Seq(cxx) ++ extraFlags ++ Seq("-c", mainDriverFile, "-o", objFile),
         targetDirFile
       ).!
       if (compileResult != 0) {
         throw new RuntimeException(s"Failed to cross-compile $mainDriverFile (exit code $compileResult)")
       }
       val arResult = Process(
         Seq(ar, "rcs", "lfFPGA.a", objFile),
         targetDirFile
       ).!
       if (arResult != 0) {
         throw new RuntimeException(s"Failed to archive lfFPGA.a (exit code $arResult)")
       }
       println("------------------------------------------------------------------------------------------------------")
       println(s"Library produced to $targetDir/lfFPGA.a.")
       println("------------------------------------------------------------------------------------------------------")
     }



   }
 }
EOF

###############################################################################
# PYNQZCU104CCWrapper.scala — actually copies the driver files
#
# The original wrapper only DEFINED platformDriverFiles, it never called
# resourceCopyBulk/generateRegDriver — which is why build/ never contained
# platform.h/CodesignTopReactor.hpp/the driver for this platform. It also
# overrides platformDriverExtraFlags with "-fpermissive", required because
# linuxphysregdriver.hpp was written for 32-bit ARM (it casts void* to
# unsigned int) and GCC rejects that by default on ARM64.
###############################################################################

RUN cat > core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/platform-wrapper/axi/PYNQZCU104CCWrapper.scala <<'EOF'
package fpgatidbits.PlatformWrapper
import chisel3._
import fpgatidbits.TidbitsMakeUtils._
object PYNQZCU104CCParams extends PlatformWrapperParams {
  val platformName = "PYNQZCU104CC"
  val memAddrBits = 32
  val memDataBits = 64
  val memIDBits = 6
  val memMetaBits = 1
  val numMemPorts = 1
  val sameIDInOrder = true
  val typicalMemLatencyCycles = 32
  val burstBeats = 8
  val coherentMem = true
}
class PYNQZCU104CCWrapper(instFxn: PlatformWrapperParams => GenericAccelerator, targetDir: String)
  extends AXIPlatformWrapper(PYNQZCU104Params, instFxn) {
  val platformDriverFiles = baseDriverFiles ++ Array[String](
    "platform-zedboard-linux.cpp", "linuxphysregdriver.hpp", "axiregdriver.hpp"
  )
  override def platformDriverExtraFlags: Seq[String] = Seq("-fpermissive")
  suggestName("PYNQZCU104CCWrapper")
  mem(0).readAddr.bits.cache := "b1100".U
  mem(0).writeAddr.bits.cache := "b1100".U
  mem(0).readAddr.bits.prot := "b10".U
  mem(0).writeAddr.bits.prot := "b10".U
  generateRegDriver(targetDir)
  resourceCopyBulk("cpp/platform-wrapper-regdriver/", targetDir, platformDriverFiles)
  println(s"=======> Driver files copied to ${targetDir}")
}
EOF

###############################################################################
# ZCU106Wrapper.scala — dedicated wrapper (same chip as PYNQZCU104CC, but
# with a clear identity for future maintenance). Uses the canonical 64-bit
# driver (UioDriver / platform-mpsoc-uio.cpp), with no flags needed.
###############################################################################

RUN cat > core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/platform-wrapper/axi/ZCU106Wrapper.scala <<'EOF'
package fpgatidbits.PlatformWrapper
import chisel3._
import fpgatidbits.TidbitsMakeUtils._
object ZCU106Params extends PlatformWrapperParams {
  val platformName = "ZCU106"
  val memAddrBits = 32
  val memDataBits = 64
  val memIDBits = 6
  val memMetaBits = 1
  val numMemPorts = 1
  val sameIDInOrder = true
  val typicalMemLatencyCycles = 32
  val burstBeats = 8
  val coherentMem = true
}
class ZCU106Wrapper(instFxn: PlatformWrapperParams => GenericAccelerator, targetDir: String)
  extends AXIPlatformWrapper(PYNQZCU104Params, instFxn) {
  val platformDriverFiles = baseDriverFiles ++ Array[String](
    "platform-mpsoc-uio.cpp", "uiodriver.hpp"
  )
  suggestName("ZCU106Wrapper")
  mem(0).readAddr.bits.cache := "b1100".U
  mem(0).writeAddr.bits.cache := "b1100".U
  mem(0).readAddr.bits.prot := "b10".U
  mem(0).writeAddr.bits.prot := "b10".U
  generateRegDriver(targetDir)
  resourceCopyBulk("cpp/platform-wrapper-regdriver/", targetDir, platformDriverFiles)
  println(s"=======> Driver files copied to ${targetDir}")
}
EOF

###############################################################################
# uiodriver.hpp / platform-mpsoc-uio.cpp — canonical 64-bit driver, via
# UIO (/dev/uioN + mmap), with no dependency on xlnk (absent from modern
# linux-xlnx kernels). Device directories/names are configurable by macro,
# with production defaults (/sys/class/uio, /dev) — this allows testing the
# logic in isolation (see test_uiodriver.cpp) without affecting production.
###############################################################################

RUN cat > core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/resources/cpp/platform-wrapper-regdriver/uiodriver.hpp <<'EOF'
#ifndef UIODRIVER_H
#define UIODRIVER_H

#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <string>
#include <dirent.h>
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>

#include "wrapperregdriver.h"

#ifndef LF_FPGA_UIO_NAME
#define LF_FPGA_UIO_NAME "lf_fpga_regs"
#endif

#ifndef LF_FPGA_UIO_MAP_SIZE
#define LF_FPGA_UIO_MAP_SIZE 0x10000
#endif

// Base sysfs directory for UIO devices. Configurable via -D so that tests
// can point the driver at a fake directory tree, without needing root
// access to the real /sys/class/uio.
#ifndef LF_FPGA_UIO_SYSFS_DIR
#define LF_FPGA_UIO_SYSFS_DIR "/sys/class/uio"
#endif

// Base directory for the device nodes (/dev/uioN). Configurable for the
// same reason as above.
#ifndef LF_FPGA_UIO_DEV_DIR
#define LF_FPGA_UIO_DEV_DIR "/dev"
#endif

class UioDriver : public WrapperRegDriver {
public:
  UioDriver(const char *uioNameHint = LF_FPGA_UIO_NAME,
            size_t mapSize = LF_FPGA_UIO_MAP_SIZE)
      : m_mapSize(mapSize), m_reg(nullptr), m_fd(-1) {
    std::string devPath = findUioDevice(uioNameHint);
    if (devPath.empty()) {
      throw "UioDriver: no UIO device found matching name hint";
    }

    m_fd = open(devPath.c_str(), O_RDWR | O_SYNC);
    if (m_fd < 0) {
      throw "UioDriver: failed to open UIO device";
    }

    void *mapped = mmap(nullptr, m_mapSize, PROT_READ | PROT_WRITE,
                         MAP_SHARED, m_fd, 0);
    if (mapped == MAP_FAILED) {
      close(m_fd);
      throw "UioDriver: mmap failed";
    }
    m_reg = reinterpret_cast<volatile AccelReg *>(mapped);
  }

  virtual ~UioDriver() {
    if (m_reg) {
      munmap((void *)m_reg, m_mapSize);
    }
    if (m_fd >= 0) {
      close(m_fd);
    }
  }

  virtual std::string platformID() { return "UioDriver"; }

  virtual void writeReg(unsigned int regInd, AccelReg regValue) {
    m_reg[regInd] = regValue;
  }

  virtual AccelReg readReg(unsigned int regInd) { return m_reg[regInd]; }

  virtual void attach(const char *name) { (void)name; }
  virtual void detach() {}

  // Exposed for testing: the same lookup logic used by the constructor.
  static std::string findUioDevice(const std::string &nameHint) {
    const char *sysDir = LF_FPGA_UIO_SYSFS_DIR;
    DIR *dir = opendir(sysDir);
    if (!dir) return "";

    std::string fallback;
    struct dirent *entry;
    while ((entry = readdir(dir)) != nullptr) {
      std::string uioName = entry->d_name;
      if (uioName.substr(0, 3) != "uio") continue;

      std::string namePath = std::string(sysDir) + "/" + uioName + "/name";
      FILE *f = fopen(namePath.c_str(), "r");
      if (!f) continue;
      char buf[256] = {0};
      if (fgets(buf, sizeof(buf), f)) {
        std::string devName(buf);
        devName.erase(devName.find_last_not_of("\n\r") + 1);
        if (devName.find(nameHint) != std::string::npos) {
          fclose(f);
          closedir(dir);
          return std::string(LF_FPGA_UIO_DEV_DIR) + "/" + uioName;
        }
      }
      fclose(f);
      if (fallback.empty()) fallback = std::string(LF_FPGA_UIO_DEV_DIR) + "/" + uioName;
    }
    closedir(dir);
    return fallback;
  }

private:
  size_t m_mapSize;
  volatile AccelReg *m_reg;
  int m_fd;
};

#endif // UIODRIVER_H
EOF

RUN cat > core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/resources/cpp/platform-wrapper-regdriver/platform-mpsoc-uio.cpp <<'EOF'
#include "platform.h"
#include "uiodriver.hpp"

// The "ZCU106Wrapper" hint matches, as a substring, the actual device name
// that sdtgen exposes in /sys/class/uio/uioN/name (e.g. "ZCU106Wrapper@a0000000"),
// as confirmed during real bring-up on the board. The LF_FPGA_UIO_NAME macro
// on its own ("lf_fpga_regs") never matches the name the generated device
// tree actually uses -- hence the hint must be passed explicitly here.
WrapperRegDriver *initPlatform(bool tracing) {
  (void)tracing;
  return new UioDriver("ZCU106Wrapper");
}

void deinitPlatform(WrapperRegDriver *driver) {
  if (driver) {
    delete driver;
  }
}
EOF
###############################################################################
# CodesignGenerator.kt — compiles the software automatically for ANY board,
# not just VerilatedTester (simulation).
#
# Original: it only compiled the generated software when
# fpgaBoard == "VerilatedTester", requiring an extra manual step
# (lfc --target-compiler ... _SwTop.lf) for any real board. This edit removes
# that restriction: swEmitter.compile() always runs, using the
# --target-compiler passed on the lfc command line (or the system's native
# compiler, if none is given).
###############################################################################

RUN python3 << 'PYEOF'
path = 'core/src/main/kotlin/org/lflang/generator/codesign/CodesignGenerator.kt'
with open(path) as f:
    content = f.read()

anchor = 'if (targetConfig.fpgaBoard.equals("VerilatedTester")) {'
patch = 'if (true) { // PATCHED: always compile software, regardless of fpgaBoard (see backlog)'

assert content.count(anchor) == 1, 'anchor not found exactly once in CodesignGenerator.kt'
content = content.replace(anchor, patch, 1)

with open(path, 'w') as f:
    f.write(content)
print('CodesignGenerator.kt patched OK')
PYEOF

###############################################################################
# fpgatidbits/Main.scala — registers ZCU106 in platformMap and fpgaPartMap
#
# Surgical edit (it does not replace the whole file, which has other
# sections not documented here) via Python, anchored on the exact existing
# PYNQZCU104CC lines.
###############################################################################

RUN python3 << 'PYEOF'
path = 'core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/Main.scala'
with open(path) as f:
    content = f.read()

anchor1 = '    "PYNQZCU104CC" -> {(f, targetDir) => new PYNQZCU104CCWrapper(f, targetDir)},'
patch1 = anchor1 + '\n    "ZCU106" -> {(f, targetDir) => new ZCU106Wrapper(f, targetDir)},'
assert content.count(anchor1) == 1, 'platformMap anchor not found exactly once'
content = content.replace(anchor1, patch1, 1)

anchor2 = '    "PYNQZCU104CC" -> "xczu7ev-ffvc1156-2-e",'
patch2 = anchor2 + '\n    "ZCU106" -> "xczu7ev-ffvc1156-2-e",'
assert content.count(anchor2) == 1, 'fpgaPartMap anchor not found exactly once'
content = content.replace(anchor2, patch2, 1)

with open(path, 'w') as f:
    f.write(content)
print('fpgatidbits/Main.scala patched OK')
PYEOF

###############################################################################
# CodesignSwEmitter.kt — propagates --target-compiler to the internally
# generated software .lf.
#
# CodesignSwEmitter.compile() creates a brand-new MainContext/TargetConfig
# from scratch, using an empty Properties() as cliArgs -- that discards any
# --target-compiler passed on the original lfc command line. The new
# TargetConfig is only rebuilt from what is WRITTEN in the generated
# _SwTop.lf file (via TargetProperty.COMPILER, keyword "compiler" in the
# .lf). This fix makes generateTarget() write that directive into the
# generated .lf, propagating the right compiler through that second
# generation pass.
###############################################################################

RUN python3 << 'PYEOF'
path = 'core/src/main/kotlin/org/lflang/generator/codesign/CodesignSwEmitter.kt'
with open(path) as f:
    content = f.read()

anchor = '''        if (targetConfig.cmakeBuildType != null) {
            builder.appendLine("  build-type: ${targetConfig.cmakeBuildType.name},")
        }'''

patch = anchor + '''
        if (targetConfig.compiler.isNotEmpty()) {
            builder.appendLine("  compiler: \\"${targetConfig.compiler}\\",")
        }'''

assert content.count(anchor) == 1, 'anchor not found exactly once in CodesignSwEmitter.kt'
content = content.replace(anchor, patch, 1)

with open(path, 'w') as f:
    f.write(content)
print('CodesignSwEmitter.kt patched OK')
PYEOF


# The same file also exists under core/build/resources/main/... (produced by
# gradle's resource processing from the directory above). This keeps both
# copies identical and patched, in case that folder already exists from a
# previous build / reused cache.
RUN mkdir -p core/build/resources/main/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/platform-wrapper/axi && \
    cp core/src/main/resources/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/platform-wrapper/axi/AXIPlatformWrapper.scala \
       core/build/resources/main/lib/chisel/reactor-chisel/fpga-tidbits/src/main/scala/fpgatidbits/platform-wrapper/axi/AXIPlatformWrapper.scala

###############################################################################
# Build
###############################################################################

RUN chmod +x gradlew

RUN ./gradlew assemble --no-daemon

###############################################################################
# PATH
###############################################################################

ENV PATH=/opt/lingua-franca/build/install/lf-cli/bin:$PATH

###############################################################################
# Tests
###############################################################################

RUN java -version

RUN gradle --version


# Pin sbt to 1.x. The lfc code generator emits build.sbt but no
# project/build.properties, so the launcher resolves whatever release is
# current at build time -- which made the image non-reproducible. From sbt
# 2.x on the launcher defaults to the sbtn thin client and leaves a server
# running as a daemon, which races the smoke tests' `rm -rf`. sbt 2.x also
# compiles build.sbt with Scala 3, while the generated build.sbt is 1.x
# (Scala 2) DSL. 1.11.7 verified against Chisel 3.6.0 / Scala 2.13.10.
ENV SBT_OPTS="-Dsbt.version=1.11.7"


RUN sbt --version



RUN lfc --help
###############################################################################
# lingua-franca user
###############################################################################

RUN useradd -m -s /bin/bash -G sudo lingua-franca

RUN echo 'lingua-franca:1234' | chpasswd

RUN echo 'lingua-franca ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/lingua-franca && \
    chmod 0440 /etc/sudoers.d/lingua-franca

# Hand over ownership of the project
RUN chown -R lingua-franca:lingua-franca /opt/lingua-franca

# Copy the sbt caches
RUN for d in .cache .ivy2 .sbt; do \
      if [ -d "/root/$d" ]; then \
        cp -a "/root/$d" "/home/lingua-franca/$d"; \
      fi; \
    done && \
    chown -R lingua-franca:lingua-franca /home/lingua-franca

RUN mkdir -p /workspace && \
    chown lingua-franca:lingua-franca /workspace

###############################################################################
# Switch to the user
###############################################################################

USER lingua-franca

WORKDIR /home/lingua-franca

###############################################################################
# Oh My Zsh
###############################################################################

RUN RUNZSH=no \
    CHSH=no \
    KEEP_ZSHRC=yes \
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
###############################################################################
# Oh My Zsh theme
###############################################################################

RUN sed -i 's/^ZSH_THEME=.*/ZSH_THEME="jonathan"/' ~/.zshrc

###############################################################################
# Copy examples
###############################################################################

RUN mkdir -p ~/test && \
    cp -r /opt/lingua-franca/test/* ~/test/

WORKDIR /home/lingua-franca 
RUN git clone https://github.com/erlingrj/reactor-chisel-benchmarks.git
RUN mkdir -p /tmp/smoketest4 && cat > /tmp/smoketest4/smoke4.lf <<'EOF'
target Codesign {
    fpgaBoard: ZCU106,
    clock-period: 10 nsec,
    timeout: 1 sec
}
reactor Fpga {
  input in: {= UInt(32.W) =}
  output out: {= UInt(32.W) =}
  reaction(in) -> out {=
    lf_set(out, lf_get(in))
  =}
}
reactor Sw {
  input in: uint32_t
  output out: uint32_t

  state cnt0: uint32_t = 0

  timer t(0, 200 nsec)

  reaction(t) -> out {=
    cnt0 += 1;
    out.set(cnt0);
  =}

  reaction(in) {=
    std::cout << std::endl
              << "[INFO] SW out = " << cnt0
              << ", HW in = " << *in.get()
              << std::endl << std::endl;
  =}
}
main reactor {
  @fpga
  fpga = new Fpga()
  sw = new Sw()
  sw.out, fpga.out -> fpga.in, sw.in
}
EOF





# Cleanup is grouped and its exit status discarded on purpose: the test's
# own result must decide this layer. Leaving `rm` as the last link of the
# && chain made a passing test fail the build. Do not hang `|| true` off
# the chain itself -- that would make the test unable to fail at all.

#   (with sbt pinned to 1.x there is no daemon, so this is defense in depth)

RUN cd /tmp/smoketest4 && \
    export PATH=/opt/lingua-franca/build/install/lf-cli/bin:$PATH && \
    lfc --target-compiler aarch64-linux-gnu-g++ /tmp/smoketest4/smoke4.lf && \
    file /tmp/smoketest4/./codesign-gen/smoke4/bin/_SwTop | grep -q "ARM aarch64" && \
    echo "SMOKE TEST 4 PASSED - software compiled automatically for ZCU106" && \
    { cd / ; sleep 3 ; rm -rf /tmp/smoketest4 2>/dev/null || rm -rf /tmp/smoketest4 || true ; }

RUN grep -q 'ZSH_THEME="jonathan"' ~/.zshrc && echo "jonathan theme configured successfully" || (echo "ERROR: theme was not applied" && exit 1)

WORKDIR /home/lingua-franca

RUN cat <<'EOF' > Makefile
# Makefile for compiling
#Case I  FPGA deploy : make all PROJECT=ExplorationMultipleReactorsCodesignAccelsOpBasics.lf ARCH=arm
#Case II simulation  : make all PROJECT=ExplorationMultipleReactorsCodesignAccelsOpBasics.lf ARCH=x86_64
#The file extension must be given explicitly; that is an arbitrary choice of mine alone.
RED      = \033[1;31m
GREEN    = \033[1;32m
YELLOW   = \033[1;33m
RESET    = \033[0m
PROJECT  ?= ExplorationMultipleReactorsCodesignAccelsOpBasics.lf
# Backwards compatibility: PROJETO was the former name of PROJECT and is
# still accepted. A PROJECT passed on the command line always wins.
ifdef PROJETO
PROJECT := $(PROJETO)
endif
ARCH ?= arm
TIMESTAMP := $(shell date +%Y%m%d_%H%M)
ifeq ($(ARCH),arm)
    TARGET_COMPILER := aarch64-linux-gnu-g++
    MODE := deploy
else ifeq ($(ARCH),x86_64)
    TARGET_COMPILER := g++
    MODE := simulation
else
    $(error invalid ARCH: '$(ARCH)'. Use ARCH=arm or ARCH=x86_64)
endif
.PHONY: all compiler deploy clean check-string
check-string:clean
	@if [ -n "$(PROJETO)" ]; then \
		printf "$(YELLOW)WARNING: PROJETO is deprecated, use PROJECT instead.$(RESET)\n"; \
	fi
	@if [ "$(MODE)" = "simulation" ]; then \
		printf "$(GREEN)Simulation mode detected in the file!$(RESET)\n"; \
		if [ "$(ARCH)" != "x86_64" ]; then \
			printf "$(RED)ERROR: file indicates simulation mode, but ARCH=$(ARCH). Use ARCH=x86_64$(RESET)\n"; \
			exit 1; \
		fi; \
	else \
		printf "$(RED)FPGA implementation mode detected!$(RESET)\n"; \
		if [ "$(ARCH)" != "arm" ]; then \
			printf "$(RED)ERROR: file indicates FPGA, but ARCH=$(ARCH). Use ARCH=arm$(RESET)\n"; \
			exit 1; \
		fi; \
	fi
all: deploy
compiler: check-string
	@printf "$(GREEN)Compiling reactors...$(RESET)\n"
	@printf "$(RED)lfc --target-compiler=$(TARGET_COMPILER) $(PROJECT)$(RESET)\n"
	lfc --target-compiler=$(TARGET_COMPILER) $(PROJECT)
	@printf "$(GREEN)End of process$(RESET)\n"
deploy: compiler
	@if [ "$(MODE)" = "simulation" ]; then \
		printf "$(YELLOW)Simulation mode detected — deploy (packaging) will not run.$(RESET)\n"; \
	else \
		rm -rf ./deploy_all_files; \
		mkdir -p ./deploy_all_files; \
		rm -rf ./deploy_all_files/*; \
		mkdir -p deploy_all_files/bin;\
		printf "$(GREEN)Packaging software and hardware implementation...$(RESET)\n"; \
		printf "$(GREEN)Copying Verilog files...$(RESET)\n"; \
		cp ./codesign-gen/$(basename $(PROJECT))/src-gen/hardware/_FpgaTop/build/ZCU106Wrapper.v ./deploy_all_files ; \
    cp ./codesign-gen/$(basename $(PROJECT))/src-gen/reactor-chisel/fpga-tidbits/src/main/resources/verilog/Q_srl.v ./deploy_all_files ; \
		printf "$(GREEN)Copying library files...$(RESET)\n"; \
		cp -r ./codesign-gen/$(basename $(PROJECT))/lib ./deploy_all_files ; \
		cp -r ./bin/$(basename $(PROJECT)) ./deploy_all_files/bin/ ; \
		cp -r ./$(PROJECT) ./deploy_all_files/$(basename $(PROJECT))_SNAPSHOT_$(TIMESTAMP).lf ; \
		printf "$(GREEN)Compressing...$(RESET)\n"; \
		tar -czf ./$(basename $(PROJECT))_$(TIMESTAMP)_deploy.tar.gz \
			./deploy_all_files/ZCU106Wrapper.v \
      ./deploy_all_files/Q_srl.v \
			./deploy_all_files/lib \
			./deploy_all_files/bin/$(basename $(PROJECT)) \
			./deploy_all_files/$(basename $(PROJECT))_SNAPSHOT_$(TIMESTAMP).lf; \
		printf "$(RED)End of packaging$(RESET)\n"; \
	fi
clean:
	@printf "$(GREEN)Cleaning artifacts...$(RESET)\n"
	@printf "$(RED)rm -rf codesign-gen$(RESET)\n"
	rm -rf codesign-gen
EOF


RUN cat <<'EOF' > ExplorationMultipleReactorsCodesignAccelsOpBasics.lf
target Codesign {
    fpgaBoard: ZCU106,
    clock-period: 10 nsec,
    timeout: 1 sec
  }
  reactor Accel_Sum {
    input A: {= UInt(32.W) =}
    input B: {= UInt(32.W) =}
    output C: {= UInt(32.W) =}
    reaction(A, B) -> C {=
      lf_set(C, lf_get(A) + lf_get(B))
    =}
  }
  
  reactor Accel_Mult {
    input C: {= UInt(32.W) =}
    output D: {= UInt(32.W) =}
    reaction(C) -> D {=
      lf_set(D, 4.U * lf_get(C))
    =}
  }

  reactor Accel_Subtrac {
    input A: {= UInt(32.W) =}
    input B: {= UInt(32.W) =}
    output C: {= UInt(32.W) =}
    reaction(A, B) -> C {=
      lf_set(C, lf_get(B) - lf_get(A))
    =}
  }
  
  
  
  reactor Hardware_ZCU106 {
  
    input A: {= UInt(32.W) =}
    input B: {= UInt(32.W) =}
    output C: {= UInt(32.W) =}
    output D: {= UInt(32.W) =}
    output E: {= UInt(32.W) =}
  
  
    r0 = new Accel_Sum()
    r1 = new Accel_Mult()
    r2 = new Accel_Subtrac()
  
    A -> r0.A
    B -> r0.B

    r0.C -> r2.A
    r1.D -> r2.B
    
    r0.C -> r1.C 
    r2.C -> E
    r0.C -> C
    r1.D -> D
    
  
  
  }


  reactor Print_Accels {
    input C: uint32_t
    input D: uint32_t
    input E: uint32_t
    reaction(C,D,E) {=
      std::cout<< "[INFO] HW Accel_Subtrac: E = C + D = "<<*E.get()<<std::endl;
      std::cout<< "[INFO] HW Accel_Sum: C = A - B = "<<*C.get()<<std::endl;
      std::cout<< "[INFO] HW Accel_Mult: D = 4 * C = "<<*D.get()<<std::endl;
    =}
  }

  
  reactor Software_PetaLinux {
    input C: uint32_t
    input D: uint32_t
    input E: uint32_t
    output A: uint32_t
    output B: uint32_t
  
    state cnt0: uint32_t = 0
    state cnt1: uint32_t = 0
  
    reaction(startup){=
      std::cout<<"[INFO]  \033[1;32mStart of the \033[0m"<<"\033[1;33mExploration Multiple Reactors Codesign \033[0m"<<"\033[1;32mproject designed by ValmyrSilva07 for Codesign..."<<"\033[0m"<<std::endl;
    =}
  
    timer t(0,200 nsec)
    reaction(t) -> A,B{=
        cnt0+=1;
        cnt1+=2;
        A.set(cnt0);
        B.set(cnt1);
        std::cout << std::endl<<"[INFO]\033[1;32m SW A = " << *A.get() << ", B = " << *B.get() <<"\033[0m"<< std::endl<<std::endl;
    =}
    p3 = new Print_Accels()


    C -> p3.C 
    D -> p3.D 
    E -> p3.E 

    reaction(shutdown){=
      std::cout<<"[INFO]  \033[1;32mEnd of the \033[0m"<<"\033[1;33mExploration Multiple Reactors Codesign \033[0m"<<"\033[1;32mproject designed by ValmyrSilva07 for Codesign..."<<"\033[0m"<<std::endl;
    =}

  }
  main reactor {
    @fpga
    fpga = new Hardware_ZCU106()
    sw = new Software_PetaLinux()
    sw.A,sw.B -> fpga.A,fpga.B  after 100 nsec
    fpga.E,fpga.C,fpga.D -> sw.E ,sw.C,sw.D after 10 usec
  
  }
  
EOF

CMD ["/bin/zsh"]

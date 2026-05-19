# Makefile for AOT-compiling the UD preprocess Halide pipeline.
# Run on a Linux/WSL desktop with Halide installed (NOT on the device).
#
# Usage for Halide 21.0.0:
#   export HALIDE_ROOT=/home/test/agnik/Halide-21.0.0
#   make all
#
# Outputs:
#   ../third_party/halide/libs/arm64-v8a/libud_preprocess_aot.a
#   ../third_party/halide/include/ud_preprocess_aot.h
#   ../third_party/halide/include/HalideBuffer.h
#   ../third_party/halide/include/HalideRuntime.h

HALIDE_ROOT ?= /home/test/agnik/Halide-21.0.0
HALIDE_INC  := $(HALIDE_ROOT)/include
HALIDE_LIB  := $(HALIDE_ROOT)/lib
HALIDE_BIN  := $(HALIDE_ROOT)/bin

# Where AOT artifacts get dropped — relative to this Makefile.
OUT_DIR := ../third_party/halide/libs/arm64-v8a
INC_DIR := ../third_party/halide/include

# Halide target string. arm-64-android = ARMv8.0a baseline, no extra features.
TARGET := arm-64-android

CXX      := g++
CXXFLAGS := -std=c++17 -O2 -fPIC -I$(HALIDE_INC)
LDFLAGS  := -L$(HALIDE_LIB) -lHalide -lz -ldl -lpthread -Wl,-rpath,$(HALIDE_LIB)

# ---- Step 1: build the generator as a shared library ----------------------
# Halide 21.0.0 uses gengen to load generator plugins (.so files)
ud_preprocess_gen.so: ud_preprocess_generator.cpp
	$(CXX) $(CXXFLAGS) -shared $< -o $@ $(LDFLAGS)

# ---- Step 2: run gengen to produce the static library + header ------------
aot: ud_preprocess_gen.so
	mkdir -p $(OUT_DIR) $(INC_DIR)
	LD_LIBRARY_PATH=$(HALIDE_LIB):$$LD_LIBRARY_PATH \
	  $(HALIDE_BIN)/gengen -p ./ud_preprocess_gen.so \
	  -g ud_preprocess -o $(OUT_DIR) \
	  -e static_library,h target=$(TARGET) -f ud_preprocess_aot
	mv $(OUT_DIR)/ud_preprocess_aot.h $(INC_DIR)/

# ---- Step 3: copy the C++ runtime headers the wrapper needs ---------------
buffer_header:
	mkdir -p $(INC_DIR)
	cp $(HALIDE_INC)/HalideBuffer.h  $(INC_DIR)/
	cp $(HALIDE_INC)/HalideRuntime.h $(INC_DIR)/

all: aot buffer_header
	@echo ""
	@echo "================================================================"
	@echo "  Halide AOT artifacts ready:"
	@echo "    $(OUT_DIR)/libud_preprocess_aot.a"
	@echo "    $(INC_DIR)/ud_preprocess_aot.h"
	@echo "    $(INC_DIR)/HalideBuffer.h"
	@echo "    $(INC_DIR)/HalideRuntime.h"
	@echo ""
	@echo "  Verify the runtime is bundled into the .a:"
	@echo "    ar t $(OUT_DIR)/libud_preprocess_aot.a | grep -i runtime"
	@echo ""
	@echo "  Now you can flip on Halide in the Android build by adding"
	@echo "  -DUSE_HALIDE_PREPROCESS to LOCAL_CFLAGS in Android.mk"
	@echo "================================================================"

clean:
	rm -f ud_preprocess_generator ud_preprocess_gen.so
	rm -rf $(OUT_DIR) $(INC_DIR)

.PHONY: all aot buffer_header clean

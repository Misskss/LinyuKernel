KDIR ?= /home/Linyu/gki-kernel/common
STRIP ?= llvm-strip
KBUILD_FLAGS := ARCH=arm64 LLVM=1 LLVM_IAS=1 KBUILD_MODPOST_WARN=1 CONFIG_DEBUG_INFO_BTF_MODULES=

obj-m := LinYuKernel.o

LinYuKernel-objs := entry.o \
                 kallsyms.o \
                 pte_window.o \
                 memory.o \
                 process.o \
                 hide.o \
                 hide_vfs.o \
                 touch.o \
                 inline_hook.o \
                 hwbp.o \
                 remote_call.o \
                 syscall_trace.o \
                 gyro.o \
                 safe_signal.o \
                 arraylist.o

ccflags-y := -Wno-declaration-after-statement

all:
	$(MAKE) -C $(KDIR) M=$(CURDIR) $(KBUILD_FLAGS) modules
	@if [ -f $(CURDIR)/LinYuKernel.ko ]; then \
		mkdir -p $(CURDIR)/../out; \
		cp -f $(CURDIR)/LinYuKernel.ko $(CURDIR)/../out/LinYuKernel.debug.ko; \
		cp -f $(CURDIR)/LinYuKernel.ko $(CURDIR)/../out/LinYuKernel.ko; \
		$(STRIP) --strip-debug $(CURDIR)/../out/LinYuKernel.ko; \
	fi

clean:
	$(MAKE) -C $(KDIR) M=$(CURDIR) $(KBUILD_FLAGS) clean
	rm -f *.ko *.o *.mod *.mod.c .*.cmd modules.order Module.symvers
	rm -f ../out/LinYuKernel.ko ../out/LinYuKernel.debug.ko ../out/LinYuKernel.release.test.ko

.PHONY: all clean

MPICXX ?= OMPI_CC=clang mpicxx
MPICC ?= OMPI_CC=clang mpicc

.PHONY: all
all:
	if [ ! -f medi/generated/medi/ampiDefinitions.h ]; then $(MAKE) -C medi all; fi
	$(MAKE) -C lulesh all

.PHONY: clean
clean:
	@echo "Cleaning build directory..."
	$(MAKE) -C lulesh clean

VPATH = $(SRC_DIR)

# Names of files (without .scad) that should not be processed
SKIP?=
SOURCES=$(filter-out $(SKIP:%=$(SRC_DIR)/%.scad), $(wildcard $(SRC_DIR)/*.scad))
AMF_TARGETS=$(patsubst $(SRC_DIR)/%.scad, $(AMF_DIR)/%.3mf, $(SOURCES))
GCD_TARGETS=$(patsubst $(SRC_DIR)/%.scad, $(GCD_DIR)/%.gcode, $(SOURCES))

OPENSCAD_BIN?=openscad
SLIC3R_BIN?=prusa-slicer

NAME_PREFIX?=''
SLIC3R_PROFILE?=''
PROCESSOR3D_PARAM?=
IMG_DIR?=''
PRINTER?=mini

RED=" \e[91m "
GRN=" \e[32m "
YEL=" \e[33m "
DEF=" \e[39m "

# Run with STRICT= to stop on a failed file
STRICT=-

all: prepare_config default finish

prepare_config:
	@echo "Prepare config files for printer $(PRINTER)"
	@echo "git root: $(GIT_ROOT)"
	cd $(GIT_ROOT)/CAD/slicing/; rm ./*.ini 2> /dev/null || true; cp -s 3Dprinter_configs/dist/$(PRINTER)/*.ini .; ls .

default: $(AMF_TARGETS)
$(AMF_DIR)/%.3mf: $(SRC_DIR)/%.scad
	@echo "\n\n"
	@echo $<
	@echo "\n"
	$(STRICT)processor3D \
		--output_folder $(GIT_ROOT)/$(OUTPUT_FOLDER) \
		--name_prefix $(NAME_PREFIX) \
		$(PROCESSOR3D_PARAM) $<

finish:
	cd $(GIT_ROOT)/CAD/slicing/; rm ./*.ini 2> /dev/null
	
# gdefault: $(TARGETS)
# $(GCD_DIR)/%.gcode: $(SRC_DIR)/%.scad
# #     @echo ============== $<
#       processor3D --output_folder $(GIT_ROOT) $<

#model:
#	echo $(f)
#	processor3D --output_folder $(GIT_ROOT) $(f)

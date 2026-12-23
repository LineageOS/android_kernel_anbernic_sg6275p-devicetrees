
# add-overlay defines the target with following naming convention:
# <base>-<board>-dtbs = base.dtb board.dtbo
#
# Combined dtb target is also generated using the fdt_overlay tool.
# dtb-y += <base>-<board>.dtb

add-overlays = $(foreach o,$1,$(foreach b,$2,$(eval $(basename $b)-$(basename $o)-dtbs = $b $o) $(basename $b)-$(basename $o).dtb))

CLIFFS_BASE_DTB += ../qcom/cliffs.dtb ../qcom/cliffs7.dtb
CLIFFS_APQ_BASE_DTB += ../qcom/cliffsp.dtb ../qcom/cliffs7p.dtb

CLIFFS_BOARDS += \
		cliffs-anbernic-rg-dds-overlay.dtbo

cliffs-dtb-$(CONFIG_ARCH_CLIFFS) += $(CLIFFS_BOARDS) $(CLIFFS_BASE_DTB) $(CLIFFS_APQ_BASE_DTB)
cliffs-overlays-dtb-$(CONFIG_ARCH_CLIFFS) += $(CLIFFS_BOARDS) $(CLIFFS_BASE_DTB) $(CLIFFS_APQ_BASE_DTB)
dtb-y += $(cliffs-dtb-y)

always-y        := $(dtb-y)
subdir-y        := $(dts-dirs)
subdir-y        += audio ../qcom/bt ../qcom/camera ../qcom/data display ../qcom/dsp ../qcom/eSE ../qcom/eva ../qcom/fingerprint ../qcom/graphics ../qcom/mm ../qcom/mmrm ../qcom/mm-sys ../qcom/nfc ../qcom/synx ../qcom/video ../qcom/wlan
clean-files     := *.dtb *.dtbo

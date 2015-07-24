In general, the [GitHub issue tracker] should be used for all open Trusted Firmware (TF) communications.

ARM licensees may contact ARM directly via their partner managers or support@arm.com.

In some cases it may be necessary to contact key TF people directly (for example, when other channels are not working). These key people are listed below.

## Maintainers
The TF maintainers are:
*   Dan Handley (dan.handley@arm.com, [danh-arm](https://github.com/danh-arm))
*   Achin Gupta (achin.gupta@arm.com, [achingupta](https://github.com/achingupta))
*   Andrew Thoelke (andrew.thoelke@arm.com, [athoelke](https://github.com/athoelke))

While all TF contributions are merged by the above maintainers, some parts are effectively sub-maintained by others. These sub-maintainers are the primary contacts for issues within their corresponding areas.

## OPTEE sub-maintainer
Jens Wiklander (jens.wiklander@linaro.org, [jenswi-linaro](https://github.com/jenswi-linaro))

Files:
*   docs/spd/optee-dispatcher.md
*   services/spd/opteed/*

## TLK SPD and NVidia platform port sub-maintainer
Varun Wadekar (vwadekar@nvidia.com, [vwadekar](https://github.com/vwadekar))

Files:
*   docs/spd/tlk-dispatcher.md
*   include/bl32/payloads/tlk.h
*   services/spd/tlkd/*
*   include/lib/cpus/aarch64/denver.h 
*   lib/cpus/aarch64/denver.S 
*   plat/nvidia/*

## MediaTek platform port sub-maintainer
Yidi Lin (林以廸, yidi.lin@mediatek.com, [mtk09422](https://github.com/mtk09422))

Files:
*   plat/mediatek/*


[GitHub issue tracker]:  https://github.com/ARM-software/tf-issues/issues
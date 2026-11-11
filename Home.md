# Welcome to the **Armbian** linux-rockchip wiki!

## Rebase Notes

### rk-6.12-rkr1.1 from rk-6.12-rkr1

| # | Commit | File | What happened | Plan |
| --- | --- | --- | --- | --- |
| 1 | `f9ac31e8590c` drm/rockchip: dw_hdmi: skip PHY debugfs without a PHY (#585) | `drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c` | The tag fixed the same NULL dereference in `5115a8e3701b`. Its fix is better: when there's no PHY it still registers the HDMI debugfs instead of skipping it. | **Drop our commit**, take the tag's fix. |
| 2 | `6bdc00dfa94e` Add Forlinx OK3572-C board support (#594) | `drivers/clk/rockchip/Kconfig` | The tag's `9cf657da6e3a` already lets `ROCKCHIP_PLL_RK3588` depend on `CPU_RK3572`. Same change, written in a different order. | **Keep the commit, use the tag's Kconfig line.** The rest of the commit (board DTS files, bindings, Makefile) applies cleanly, and the tag has no Forlinx RK3572 boards of its own. |
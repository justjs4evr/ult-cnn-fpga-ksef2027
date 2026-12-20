# Figures

Figures of the KSEF 2027 paper (v27, Korean labels), copied unchanged from its LaTeX bundle (`figs_v/`, `figs/`).
The paper numbers drawings (그림, Fig.) and experiment photos (실험 사진, Photo) separately.
TikZ sources are in [`sources/`](sources) (shared style in `common.tex`; build with `xelatex fig_<name>.tex`).

| Paper v27 | Content | File |
|---|---|---|
| Fig. 1 | Design and verification flow | [`fig_process.pdf`](fig_process.pdf) |
| Fig. 2 | System overview | [`fig_system.pdf`](fig_system.pdf) |
| Fig. 3 | Preprocessing | [`fig_preproc.pdf`](fig_preproc.pdf) |
| Fig. 4 | Accelerator datapath | [`fig_accel.pdf`](fig_accel.pdf) |
| Fig. 5 | Confusion matrix | [`fig_confusion.pdf`](fig_confusion.pdf) |
| Fig. 6 | Latency by measured interval | [`fig_latency.pdf`](fig_latency.pdf) |
| Photo 1 | Webots track and camera view | [`photo1_track.png`](photo1_track.png), [`photo1_cam.png`](photo1_cam.png) |
| Photo 2 | Vehicle and physical track | [`photo2_car.png`](photo2_car.png), [`photo2_track.png`](photo2_track.png) |

Supplementary figures, in the v27 bundle but no longer shown in the paper:

| Content | File |
|---|---|
| Tang Nano 20K pins and GW2AR placement | [`fig_board.pdf`](fig_board.pdf) |
| Tang Nano 20K pins only | [`sources/fig_board_pins.pdf`](sources/fig_board_pins.pdf) |
| Frame processing sequence (FSM) | [`fig_fsm.pdf`](fig_fsm.pdf) |

The board photograph in the two board figures is from Sipeed's official pin diagram and is not covered by this repository's license.

Full hashes are in [`../PROVENANCE.md`](../PROVENANCE.md).

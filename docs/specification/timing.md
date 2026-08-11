# Two-Phase Timing

`φT` and `φX` must not overlap. `φT` completes link transfers, then combinational logic is allowed to settle before `φX` commits node results. The single-step button produces a complete `φT + φX` pair and must not produce only one phase.

The first revision defaults to 100 Hz; 500 Hz and 1 kHz will be evaluated after measurement passes. A final frequency of 20 kHz is not promised in advance. Each board input should reshape the phases, and phase overlap and timing margin must be measured at the farthest board.

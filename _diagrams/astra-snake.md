# Astra Plays Snake

The foregrounds are editable. To regenerate a framed figure from the blog
root, use the matching name (`sweep`, `perfect`, `teacher` or `frozen`) and an unused
output path. Preview at both full and article widths before replacing the
corresponding file in `images/`.

```sh
name=sweep
python3 -B .agents/skills/bmforge-graphics/scripts/compose.py \
  "_diagrams/astra-${name}.en.svg" --project 'Ax3l 6.x' \
  --logo images/bear_and_moose.png \
  --output "/tmp/2027-01-02-astra-${name}.en.svg"
```

## Evidence

The paths below refer to the Ax3l repository. Each scored trial used
seeds 1970, 42137 and 8675309, with 1,500 games per seed. The 66-game
integration runs are separate.

1. **Sweep** illustrates the intended path, not an observed move trace.
   At tag v6.0.5 use `evaluation/uc06-04/config.json` for the dimensions
   and initial allowance. Take the maximum of `result.epochs[].score` for
   each file in `evaluation/uc06-04/runs/`. Average those three maxima.
2. **Perfect** plots the final 34 entries of `result.epochs` in
   `evaluation/uc06-10/runs/1970.json` at v6.0.5. Each bar has one SVG
   unit of height per point. The change in colour marks the first game
   with epsilon zero. The label refers to the configured probability,
   regardless of the number of moves replaced.
3. **Teacher** follows `examples` and `Trainer.train` in
   `evaluation/uc06-11/training.py` and `Policy.forward` in
   `evaluation/uc06-11/model.py`. The lower lane shows a policy decision
   with exploration off. The reports do not count calls to each network.
   For the comparison, match each of the 51 full boards to the same
   master seed, episode number and episode seed in UC-06-10, then compare
   `steps`. The paired runs changed both the policy and its inputs.
4. **Frozen** uses update 22 in [the UC-06-12 reports](https://github.com/NadimGhaznavi/ax3l/blob/c2e450338cf28c8e3d04092c14425e8d1348ca99/evaluation/uc06-12/updates.md#update-22).
   Each row groups 32 fresh games by outcome. Rectangles count full boards.
   Circles count the remaining games. The two players came from different
   training runs. Both were scheduled to play next. The best retained
   networks in update 23 are a separate test. All figures in this panel
   come from Astra’s replica and remain unverified in Snake Lab.

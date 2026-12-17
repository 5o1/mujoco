# MuJoCo Core 4.2.0.dev1045057452+concon.pl1

This build is based on upstream MuJoCo commit
`77356b8709dd70d2978b56a459ba94dec50df2a9` (the official nightly
4.2.0.dev1045057452). It adds one opt-in, per-joint feature and changes
nothing for models that do not enable it.

## Predictive joint limits

Set `predictivelimit="true"` in MJCF on a limited slide or hinge joint.
In C, use `mjsJoint.predictive_limits` and read the compiled flag from
`mjModel.jnt_predictivelimit`. The Python names are
`MjSpec.joint(name).predictive_limits` and `MjModel.jnt_predictivelimit`.

The default is false. Opted-in joints reserve both limit rows and retain the
joint's own impedance on separated sides. The joint-limit position,
velocity, and force sensors read the nearer side, with the lower side
selected at an exact tie.

The separated-side landing reference matches the step map in discrete
integration and in Euler with implicit damping disabled, subject to
regularization and solver tolerance. Implicitfast landing is approximate
when damping or other implicit velocity terms matter. The companion Warp
backend's float32 position readback limits resolution near the stop.

## Validation

With the attribute off, the CPython 3.12 wheel matched the official nightly
bit for bit on ten closed-loop replay cases (45,514 steps in total). With
the attribute on, it reproduced all 288 recorded summary rows of the
predictive-limit variant exactly. On CPython 3.11 and 3.12 the native suite
recorded 5,174 passes, one failure shared with upstream (a repeated XML
assets include), one skip and one disabled test. The binding suite recorded
691 passes and 33 skips for each ABI.

Pair it with MuJoCo Warp `4.1.0+concon.pl1` from the companion
`5o1/mujoco_warp` release for GPU batches.

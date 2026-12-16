# MuJoCo Core 4.2.0.dev1045057452+concon.pl1

Draft for review. This build is based on upstream MuJoCo commit
`77356b8709dd70d2978b56a459ba94dec50df2a9`.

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

The final CPython 3.12 wheel matched the official nightly bit for bit on
the ten attribute-off W7 replay cases and reproduced all 288 recorded
variant (a) A-key summary rows. On CPython 3.11 and 3.12, the native suite
recorded 5,174 passes, one shared upstream failure, one skip, and one
disabled test per fork run. The shared failure concerns a repeated XML
assets include. The binding suite recorded 691 passes and 33 skips for
each ABI. The companion Warp wheel remains at its suite gate.

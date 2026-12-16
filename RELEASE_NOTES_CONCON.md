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

The W10 source prototype matched the ordinary upstream paths bit for bit
with the attribute off on the ten W7 replay cases. Its constraint,
collision, and sensor suites passed in double precision. The final wheel
identity and full-suite receipts are recorded in the maintained-build
verification report.

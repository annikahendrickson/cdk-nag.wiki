1. Add an import for cdk Aspects or monocdk Aspects, depending on what your project uses
- python example: `from cdk_nag import NIST80053Checks`
2. Add the line to add the aspect to your app/stack
- python example: `cdk.Aspects.of(app).add(NIST80053Checks())`
3. Run the `cdk synth` command to see all of the noncompliance errors within your stack 
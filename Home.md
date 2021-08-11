Welcome my cdk-nag wiki! Over the course of summer 2021, I worked on the cdk_nag project to add in cdk Aspects that check for NIST 800-53 compliance. Here's a brief overview on how I did it and how everything works.

### How to use Secure Aspects on your CDK stack
1. Add an import for cdk Aspects or monocdk Aspects, depending on what your project uses
- python example: `from cdk_nag import NIST80053Checks`
2. Add the line to add the aspect to your app/stack
- python example: `cdk.Aspects.of(app).add(NIST80053Checks())`
3. Run the `cdk synth` command to see all of the noncompliance errors within your stack 

### How the checks/rules are decided
The rules we implement come straight from the AWS Config NIST 800-53 conformance pack. [These](https://docs.aws.amazon.com/config/latest/developerguide/operational-best-practices-for-nist-800-53_rev_4.html) are the rules we worked on implementing this summer.

### How to implement and contribute a new rule check
1. Write a user story with clear acceptance criteria and add it to the project's issue board [example](https://github.com/cdklabs/cdk-nag/issues/18)
2. Create a new file for the rule check, named with the convention nist80053\<service\>\<config rule name\>.ts (ex: nist80053IAMGroupMembership.ts). Place the file in src/NIST-800-53/rules/\<service\>, and create the relevant folder if necessary.
3. Write the code for the compliance check -- by convention the check should return false if any noncompliant criteria is met and only return true once at the end of the check.
4. Add the check to the exports in the service folder's index.ts file
5. Go to the overarching aspect file, in this case src/NIST-800-53/nist80053.ts, and add the rule check to the service function. If there is none, create it. Use the conformance pack rule descriptions to create an appropriate error message for the rule check.
6. Create tests for the new rule check in the correct service test file. For example, the tests for nist80053IAMGroupMembership.ts will go in test/NIST-800-53/NIST-800-53-IAM.test.ts. The test cases should cover as many use and edge cases as reasonably possible. 
7. To use your test file to test your code, run 'yarn jest run test/NIST-800-53/NIST-800-53-\<service\>.test.ts --verbose=true'. To run all of the tests use npx projen test, and to build use npx projen build. 
8. Before committing or pushing anything, it's important to use both test and then build the entire project to ensure there are no surprise changes. 
9. After the new rule check passes all tests, add the necessary documentation to the RULES.md file and commit it to your fork. 

### Files and where things go
src


### Other Info

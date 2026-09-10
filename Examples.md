# Examples

A couple of representative test cases showing how to use `act-test-runner`. See the [README](https://github.com/pshevche/act-test-runner#readme) for a quick taste, and the [Known limitations](Known-limitations) page for constraints to keep in mind.

## Assert on the workflow file execution

```JavaScript
test('custom workflow', async () => {
  const result = await new ActRunner()
    .withWorkflow({
      body: `
name: Simple passing workflow
on: [push]

jobs:
  successful_job:
    runs-on: ubuntu-latest
    steps:
      - name: Successful step
        run: echo "Hello, World!"
  `,
    })
    .run();

  expect(result.status).toBe(ActExecStatus.SUCCESS);
  expect(result.output).toContain('Hello, World!');
  expect(Object.keys(result.jobs).length).toBe(1);

  const successfulJob = result.jobs['successful_job']!;
  expect(successfulJob.status).toBe(ActExecStatus.SUCCESS);
  expect(successfulJob.output).toContain('Hello, World!');
});
```

## Set additional workflow inputs

```JavaScript
test('custom workflow with inputs', async () => {
  const result = await new ActRunner()
    .withWorkflow({
      body: `
name: Simple workflow printing a couple of environment variables
on: [push]

jobs:
  print_greeting:
    runs-on: ubuntu-latest
    steps:
      - name: Print greeting from env variables
        run: echo "$GREETING, $NAME!"
  `,
    })
    .withEnv({ values: { GREETING: 'Hello', NAME: 'Bruce' } })
    .run();

  expect(result.status).toBe(ActExecStatus.SUCCESS);
  const job = result.jobs['print_greeting']!;
  expect(job.status).toBe(ActExecStatus.SUCCESS);
  expect(job.output).toContain('Hello, Bruce!');
});
```

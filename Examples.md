# Examples

Representative test cases showing how to use `act-test-runner`. See the [README](https://github.com/pshevche/act-test-runner#readme) for a quick taste, and the [Known limitations](Known-limitations) page for constraints to keep in mind.

## Basic workflow execution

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

## Inspecting job and step results

Each job result exposes its own `steps`, so you can assert on individual step outcomes, not just the job as a whole.

```JavaScript
test('workflow with multiple steps', async () => {
  const result = await new ActRunner()
    .withWorkflow({
      body: `
name: Two-step workflow
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Install
        run: echo "Installing dependencies"
      - name: Test
        run: exit 1
  `,
    })
    .run();

  expect(result.status).toBe(ActExecStatus.FAILED);

  const [install, test] = result.jobs['build']!.steps;
  expect(install!.status).toBe(ActExecStatus.SUCCESS);
  expect(test!.status).toBe(ActExecStatus.FAILED);
});
```

## Selecting which event triggers a workflow

`withEvent` lets you pick which of a workflow's triggers to run with, so you can test each event handling path in isolation.

```JavaScript
test('workflow triggered by a specific event', async () => {
  const result = await new ActRunner()
    .withWorkflow({
      body: `
name: Workflow reacting to issues and pull requests
on: [issues, pull_request]

jobs:
  on_issue:
    runs-on: ubuntu-latest
    if: github.event_name == 'issues'
    steps:
      - run: echo "Handling an issue"
  on_pull_request:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - run: echo "Handling a pull request"
  `,
    })
    .withEvent('pull_request')
    .run();

  expect(result.jobs['on_issue']!.status).toBe(ActExecStatus.SKIPPED);
  expect(result.jobs['on_pull_request']!.status).toBe(ActExecStatus.SUCCESS);
});
```

See the README for an example of also passing a custom event payload (as a file or a plain object) alongside the event type.

## Passing values to a workflow

```JavaScript
test('passing environment variables to a workflow', async () => {
  const result = await new ActRunner()
    .withWorkflow({
      body: `
name: Workflow reading environment variables
on: [push]

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - run: echo "$GREETING, $NAME!"
  `,
    })
    .withEnv({ values: { GREETING: 'Hello', NAME: 'Bruce' } })
    .run();

  expect(result.status).toBe(ActExecStatus.SUCCESS);
  expect(result.jobs['greet']!.output).toContain('Hello, Bruce!');
});
```

`withInputs`, `withSecrets`, and `withVariables` accept the same `{ values, file }` shape to configure workflow inputs, secrets, and repository/environment variables, respectively. Values can be loaded from a file, set inline, or both combined, with inline values taking precedence.

## Restricting a job matrix

By default, a matrix job runs with every combination defined in the workflow. `withMatrix` restricts it to a single combination.

```JavaScript
test('restricting which matrix combination runs', async () => {
  const result = await new ActRunner()
    .withWorkflow({
      body: `
name: Matrix workflow
on: [push]

jobs:
  greet:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        greeting: [Hello, Hallo]
        name: [Bruce, Falco]
    steps:
      - run: echo "${{ matrix.greeting }}, ${{ matrix.name }}!"
  `,
    })
    .withMatrix({ greeting: 'Hallo', name: 'Bruce' })
    .run();

  const job = Object.values(result.jobs)[0]!;
  expect(job.status).toBe(ActExecStatus.SUCCESS);
  expect(job.output).toContain('Hallo, Bruce!');
  expect(job.matrix).toStrictEqual({ greeting: 'Hallo', name: 'Bruce' });
});
```

## Capturing output with a custom listener

By default, workflow output is only available on the result object once the run completes. A custom `ActOutputListener` receives output as it's produced, which is useful for streaming logs or asserting on specific messages.

```JavaScript
class CollectingListener implements ActOutputListener {
  messages: string[] = [];

  onOutput(output: ActOutput): void {
    this.messages.push(output.message.trim());
  }
}

test('forwarding output to a custom listener', async () => {
  const listener = new CollectingListener();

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
    .forwardOutput(listener)
    .run();

  expect(result.status).toBe(ActExecStatus.SUCCESS);
  expect(listener.messages).toContain('Hello, World!');
});
```

## Persisting cache entries in a custom directory

`withCacheServer` points `actions/cache` at a local directory, so cached files can be inspected after the run instead of disappearing with the container.

```JavaScript
test('persisting cache entries in a custom directory', async () => {
  const result = await new ActRunner()
    .withWorkflow({
      body: `
name: Workflow storing a file in cache
on: [push]

jobs:
  cache_file:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/cache@v4
        with:
          path: greeting.txt
          key: greeting-cache
      - run: echo "Hello, World!" > greeting.txt
  `,
    })
    .withCacheServer({ path: '/tmp/act-cache' })
    .run();

  expect(result.status).toBe(ActExecStatus.SUCCESS);
});
```

`withArtifactServer` works the same way for `actions/upload-artifact` and `actions/download-artifact`. Note that those actions require an `ACTIONS_RUNTIME_TOKEN` environment variable to be set, for example via `withEnv({ values: { ACTIONS_RUNTIME_TOKEN: 'irrelevant' } })`.

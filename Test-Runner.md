# Running unit tests

It's possible to run unit tests asynchronously providing you have vim-dispatch installed. Although not necessary, for best results, run OmniSharp inside Tmux. The tests will run inside a Tmux split window (if possible) and once they have finished, the results will be shown in the quickfix window. If there are any errors, the stacktrace is navigable with the usual ```:cn``` and ```:cp``` commands.

![Unit tests inside OmniSharp](https://pbs.twimg.com/media/BpALp3mCUAAO1R_.png)

The defaults assume that you are running NUnit and that nunit-console.exe is in your $PATH. The commands to run the tests are configured on the server [here](https://github.com/nosami/OmniSharpServer/blob/0fc2fab6c44a19c6555248aa903c1e076afbd865/OmniSharp/config.json#L10)
. 

I haven't tested any other runners, but I can't see any reason why it shouldn't work.
```js
"TestCommands": {
    "All": "nunit-console.exe -nologo {{AssemblyPath}}",
    "Fixture": "nunit-console.exe -nologo {{AssemblyPath}} -run={{TypeName}}",
    "Single": "nunit-console.exe -nologo {{AssemblyPath}} -run={{TypeName}}.{{MethodName}}"
  }
```

{{AssemblyPath}}, {{TypeName}} and {{MethodName}} are substituted by the server depending on the current context.


@sp3ctum pointed out to me that on Ubuntu you may need to use the following settings to get line numbers to be picked up by the console runner

```js
"TestCommands": {
    "All": "mono --debug /usr/lib/nunit/nunit-console.exe -nologo {{AssemblyPath}} -config=Debug",
    "Fixture": "mono --debug /usr/lib/nunit/nunit-console.exe -nologo {{AssemblyPath}} -run={{TypeName}} -config=Debug",
    "Single": "mono --debug /usr/lib/nunit/nunit-console.exe -nologo {{AssemblyPath}} -run={{TypeName}}.{{MethodName}} -config=Debug"
  }
```
The following are my mappings for running tests

```vim
nnoremap <leader>rt :OmniSharpRunTests<cr>
nnoremap <leader>rf :OmniSharpRunTestFixture<cr>
nnoremap <leader>ra :OmniSharpRunAllTests<cr>
nnoremap <leader>rl :OmniSharpRunLastTests<cr>
```

```:OmniSharpRunTests``` will either run a single test (if the cursor is inside a test method body), or a test fixture (if the cursor is outside a method body)

```:OmniSharpRunTestFixture``` will run all tests inside a test fixture.

```:OmniSharpRunAllTests``` runs all tests that are within the current assembly.

```:OmniSharpRunLastTests``` repeats the last test run (useful when you're not in your test fixture any more).

OmniSharp is pretty dumb about this - it doesn't know (or care) if the test method or fixture is an actual test or just a regular method or class. 
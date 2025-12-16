### version information

```
pre-commit version: 4.5.0
git --version: git version 2.42.0
sys.version:
    3.10.2 (main, Jul 27 2022, 08:51:10) [Clang 13.1.6 (clang-1316.0.21.2.5)]
sys.executable: /Users/user/.pyenv/versions/3.10.2/bin/python3.10
os.name: posix
sys.platform: darwin
```

### error information

```
Interrupted (^C): KeyboardInterrupt:
```

```
Traceback (most recent call last):
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/error_handler.py", line 73, in error_handler
    yield
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/main.py", line 401, in main
    return hook_impl(
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/commands/hook_impl.py", line 272, in hook_impl
    return retv | run(config, store, ns)
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/commands/run.py", line 445, in run
    return _run_hooks(config, hooks, skips, args)
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/commands/run.py", line 296, in _run_hooks
    current_retval, prior_diff = _run_single_hook(
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/commands/run.py", line 193, in _run_single_hook
    retcode, out = language.run_hook(
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/lang_base.py", line 191, in basic_run_hook
    return run_xargs(
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/lang_base.py", line 171, in run_xargs
    return xargs.xargs(cmd, file_args, target_concurrency=jobs, color=color)
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/xargs.py", line 179, in xargs
    for proc_retcode, proc_out, _ in results:
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/xargs.py", line 171, in run_cmd_partition
    return cmd_fn(
  File "/Users/user/.pyenv/versions/3.10.2/lib/python3.10/site-packages/pre_commit/util.py", line 197, in cmd_output_p
    if not bts:
KeyboardInterrupt
```

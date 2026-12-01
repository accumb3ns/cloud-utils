# cloud-utils

Small command-line helpers for working with cloud accounts.

## sns-pretty

Pretty-prints AWS security events as a short, readable summary:

- EventBridge events, including raw-JSON alert emails from SNS. The unsubscribe footer and wrapped lines are fine, so you can paste the whole email.
- CloudTrail records and log files (`{"Records": [...]}`).
- `aws cloudtrail lookup-events` output.

```
$ aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventId,AttributeValue=<id> | sns-pretty
========================================================================
AttachRolePolicy  (iam)  ok
  when:    2026-11-30 9:40:07 PM EST (02:40:07 UTC)
  who:     role ExampleRole/session
  from:    203.0.113.10  [aws-sdk-java/2.31.78 ...]
  request:
    {
      "policyArn": "arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess",
      "roleName": "example-role"
    }
```

The output has short layouts for API calls (failed calls show the error code), console sign-ins and GuardDuty findings. Any other event type is printed as indented JSON. Pass `-f` to also print the full event.

With no piped input, it reads the clipboard. It tries `powershell.exe` (WSL), `pbpaste` (macOS), `wl-paste` (Wayland), then `xclip` or `xsel` (X11). Times are shown in the local time zone (set `TZ` to change it), with UTC alongside.

Control characters in event fields are printed as `\xNN` escapes. Fields such as `userAgent` can be set by whoever made the API call, so this stops them from sending escape sequences to your terminal.

Requires Python 3.9 or later, with no other dependencies.

```bash
git clone https://github.com/accumb3ns/cloud-utils.git
sudo ln -s "$PWD/cloud-utils/sns-pretty" /usr/local/bin/sns-pretty
```

## License

[MIT](LICENSE)

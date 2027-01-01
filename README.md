# pr-assets

Images referenced from pull requests in
[virtue-initiative/virtue-initiative](https://github.com/virtue-initiative/virtue-initiative).

## Why this repo exists

GitHub's own uploader — the one that gives you a `user-attachments` link when you
drag a file into a comment box — only works from a signed-in browser session.
There's no API for it, so anything scripted (or written by an agent) can't put a
screenshot in a PR that way.

The workaround is to host the image in a repo and link it. That's all this is.

It has to be **public**: GitHub proxies images through its own cache, and the
proxy can't authenticate to a private repo, so a `raw.githubusercontent.com`
link from a private repo renders as a broken image.

## Layout

One directory per pull request:

```
pr/<pr-number>/<descriptive-name>.png
```

Reference it from the PR body with the raw URL:

```markdown
![Status dialog on Windows](https://raw.githubusercontent.com/virtue-initiative/pr-assets/main/pr/623/windows-status-dialog.png)
```

Keep the names descriptive rather than sequential (`windows-status-dialog.png`,
not `screenshot-3.png`) — they're the alt text and the only index anyone gets.

## Housekeeping

Nothing here is built, deployed, or referenced by any code. Deleting a
directory only breaks the images in the PR that pointed at it, so it's safe to
prune once a PR is merged and its screenshots stop being interesting — though
they're small, and leaving them keeps merged PRs readable.

## Contents

- `pr/623/` — consistent status pages on Linux, Windows and Android (#622).
- `pr/624/` — consistent status screens on macOS and iOS (#622).
- `pr/645/` — client usability fixes on Mac and iOS (#630, #631, #633, #634).
- `pr/954/` — the custom server URL on the sign-in form (#953).
- `pr/977/` — the page in "Report an issue" (#946).
- `pr/955/` — the "Plans and progress" page (#918).
- `pr/988/` — X-Wing on the security page (#972).
- `pr/991/` — the Android 11 minimum (#986).
- `pr/992/` — partner and newsletter counts on the admin page (#944, #945), seeded data.
- `pr/999/` — the three new shipped items on the "Plans and progress" page (0.1.10).
- `pr/1000/` — the 0.1.10 release notes post.
- `pr/1005/` — editing an announcement on the admin page (#996), test data.
- `pr/1007/` — the no-email warning on issue reports (#1002), made-up text.
- `pr/1004/` — `virtue` shell completion (#997), output from a test container.
- `pr/780/` — Android disclosure and permissions steps in both builds (#780), stock emulator.
- `pr/780/` — Android disclosure and permissions steps in both builds (#780), stock emulator.
- `pr/950/` — the Installed apps wording in the Android setup steps, signed out.
- `pr/959/` — a new API error message on the web sign-in page (#959), made-up address.
- `pr/1016/` — the iOS Report an Issue sheet with the capsule Send Report button (#1016), signed out, example text.
- `pr/1019/` — the status headline on Windows, Android, macOS and iOS (#1019), dev@dev.com test account.
- `pr/1018/` — sign-in errors (wrong password, server unreachable) on Android, Windows, macOS and iOS (#1018), dev@dev.com test account, local stack.
- `pr/1023/` — monitoring paused, still paused after a restart, and resumed, on Windows, macOS, Android and iOS (#1023), dev@dev.com test account.
- `pr/1029/` — the help pages' contact box before and after "Copy email address" (#1029), local site preview.
- `pr/924/` — Google Play phone screenshots (1080×1920) and the 1024×500 feature graphic (#924), emulator against a local stack, seeded test account renamed to sam@example.com.
- `pr/1032/`: the website's third party licenses page, with the website and web app sections, and its footer link (#1032), local site preview.
- `pr/1033/`: the Android Licenses menu item and screen (#1033), emulator.
- `pr/1035/`: the Windows Licenses menu item and page (#1035), Windows VM, signed out.
- `pr/1034/`: the macOS and iOS Licenses screens and their menu entries (#1034), dev builds on the test Mac and iOS Simulator.
- `pr/1036/`: the web app's Devices page with a 0.1.10 Android client and a branch Windows build both online after removing the hash server (#1036), local dev stack, seeded dev data.
- `pr/1037/`: Android and Windows apps after upgrading to the encrypted state file (still signed in) and after damaging it (signed out) (#1037), dev builds on the test emulator and VM, local dev stack.
- `pr/1041/`: the sign-in form with a wrong-password error directly below the Sign in button on Android, iOS, macOS and Windows (#1041), dev builds on the test devices, dev account.
- `pr/1042/`: every expandable section closed and open on Android, iOS, macOS and Windows (#1042), dev builds on the test devices, dev account.
- `pr/781/`: iOS Simulator (iOS 18.6) dev build of #781 after merging staging: consent alert, sign-in error, Advanced, footer links, menu and Delete Account, dev account.
- `pr/1045/`: the new sign-out confirmation on the Windows VM and the Android emulator, dev builds with the dev account.
- `pr/1050/`: the admin page Versions section (#1050) on a local stack with seeded data, dev account.
- `pr/1051/`: the home page features table with its two new rows (#1051), local landing dev server.
- `pr/devices-last-batch/`: the Devices page with Last upload from `last_batch_at`, local stack with seeded data, dev account.
- `pr/855-ios-signout/`: iOS Simulator Status Details before signing out (last page www.iana.org) and after signing back in (no last page, extension still On) (#855), dev build, local stack, dev account.
- `pr/1060-device-link/` — signing in and signing up from a device (#1060).
- `pr/1080/`: the Protected Screen log entry and report, and the Android disclosure and What Virtue monitors screens (#1080), local stack with seeded data, dev account, emulator.
- `pr/1086/`: the Windows sign-in form with typed text (#1086), Windows VM, dev account.
- `pr/play-disclosure/`: the new Android Accessibility disclosure, also on a small phone and with large text, dev build on the test emulator, signed out.
- `pr/blur-when-text-unread/`: screenshots as sent when text recognition works, when it fails today and when it fails after the change, made-up text and shapes only.
- `pr/tell-partners-account-deleted/`: the account deleted email and the delete dialog, local stack, made-up names.
- `pr/honest-monitoring-wording/`: DNS check settings, help pages and privacy policy, local stack.
- `pr/1109/` — "logs" renamed to "activity" in the web app, seeded data.
- `pr/1110/` — a failed device save shown inside its dialog, seeded data.
- `pr/1111/` — partner Remove position and Partners loading state, seeded and mocked data.

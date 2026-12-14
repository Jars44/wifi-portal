# Contributing

This repository is a personal exploration project. Contributions that help test the firmware on real hardware or fix a concrete problem are welcome.

## Before you start

1. Fork the repository.
2. Create a feature branch for your change.
3. Make your changes in the branch.

## Make changes

Keep each change focused on one problem. Update `README.md` when a setting, a step, or a file changes. Do not commit passwords, keys, tokens, or other private values. The access point password in `src/main.cpp` stays empty for an open network unless a contributor changes it locally for a test.

## Test your change

Build and upload the firmware with PlatformIO:

```bash
platformio run --target upload
```

Watch the serial output while the board starts and while a device connects:

```bash
platformio device monitor
```

Test on an ESP8266 NodeMCU v2 or a compatible board when you can. Note the board, the change, and the result in your pull request. If you cannot test on hardware, say so in the pull request and describe the build result instead.

## Submit a pull request

1. Push your branch.
2. Open a pull request against the `main` branch.
3. Describe what changed, why it changed, and how you tested it.
4. Link the related issue when one exists.

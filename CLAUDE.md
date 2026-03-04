# CLAUDE.md — ATS (Automated Testing System)

## Project Overview

ATS is a Python-based automated testing framework for IoT router devices and smart home peripherals (air conditioners, WiFi devices, ZigBee devices, lights, doors). It provides CLI and GUI interfaces for test execution, device simulation, and result reporting.

**Primary author**: Kobe Gong (2017–2018)

## Tech Stack

- **Language**: Python 2/3 compatible
- **Test runner**: `nose` (1.3.7)
- **GUI**: wxPython 4
- **Communication**: pyserial, paramiko (SSH), requests (HTTP), raw sockets, telnet
- **Reporting**: Custom HTML output plugin, XUnit XML, Excel (xlwt)
- **Configuration**: INI files (`config.ini`)
- **Database**: SQLite3 (router device DB)

## Repository Structure

```
ATS/
├── CLI.py                  # Command-line interface entry point
├── MainFrame.py            # wxPython GUI main frame
├── TestManager.py          # wxPython app entry point (GUI launcher)
├── config.ini              # Runtime configuration (paths, serial ports, network, credentials)
├── requirements.txt        # Python dependencies (45 packages, pinned versions)
│
├── basic/                  # Core framework internals
│   ├── base.py             # Base class for test cases
│   ├── case.py             # Case class — manages individual test case lifecycle
│   ├── suite.py            # Suite class — manages test suite execution
│   ├── task.py             # Task management
│   ├── async_task.py       # Asynchronous task handling
│   ├── main_test_funcs.py  # Main test orchestration functions
│   ├── test_report.py      # Test report generation
│   ├── log_tool.py         # MyLogger — structured logging utility
│   └── cprint.py           # Thread-safe colored console output
│
├── framework/              # Test framework abstraction
│   └── framework.py        # TestCase base class (nose-compatible, defines setup/teardown/test)
│
├── APIs/                   # Shared utilities and base methods
│   ├── common_APIs.py      # Utility functions (CRC, file I/O, system commands, locking)
│   └── common_methods.py   # CommMethod class — base methods for all test cases
│
├── connections/            # Communication protocol implementations
│   ├── http.py             # HTTP/REST API client
│   ├── my_socket.py        # TCP/IP socket wrapper
│   ├── my_serial.py        # Serial port communication
│   ├── my_ssh.py           # SSH client
│   ├── my_telnet.py        # Telnet client
│   └── win_network.py      # Windows network utilities
│
├── protocol/               # Device protocol implementations
│   ├── devices.py          # Device simulator implementations (~51KB, largest file)
│   ├── air_protocol.py     # Air conditioner protocol
│   ├── wifi_protocol.py    # WiFi device protocol
│   ├── light_protocol.py   # Light device protocol
│   ├── zb_devices.py       # ZigBee device definitions
│   ├── zigbee_UART_protocol.py  # ZigBee UART protocol
│   ├── protocol_process.py # Protocol processing base
│   └── config/
│       └── door_conf.py    # Door device configuration
│
├── router_msg/             # Router message API layer
│   ├── router_management.py       # Router management messages
│   ├── router_device_management.py # Device management (add/delete)
│   ├── room_hoompage_management.py # Room and homepage management
│   ├── device_control.py          # Device control messages
│   ├── air_control.py             # Air conditioner control
│   └── diy.py                     # Custom message builder
│
├── testcases/              # Test case implementations
│   └── ats_XXXXXXXX_*_test.py     # Test files (8-digit ID naming pattern)
│
├── patch/                  # Framework patches/plugins
│   └── htmloutput.py       # Custom HTML test report nose plugin
│
├── sim.py, dev_sim.py, appsim.py  # Device simulators (top-level)
├── air.py, zb_dev.py, socket_app.py  # Protocol-specific simulators
└── demo_*.py               # Demo scripts (multiprocess, multithread, pools)
```

## Class Hierarchy

```
framework.TestCase (nose unittest)
  └── basic.base.Base (logging, connections, config)
        └── APIs.common_methods.CommMethod (DB queries, message routing, assertions)
              └── testcases.*.Test (actual test implementations)
```

## Test Case Conventions

### File naming
Test files follow the pattern: `ats_XXXXXXXX_description_test.py` where `XXXXXXXX` is an 8-digit case ID.

### Test structure
```python
@register_caseid(casename=__name__)
class Test(common_methods.CommMethod):
    def run(self):
        # Test logic here
        return self.case_pass()  # or self.case_fail()

if __name__ == '__main__':
    Test().test()
```

### Key methods available in test cases
- `self.case_pass()` / `self.case_fail()` — mark test result
- Database query methods via CommMethod
- Message building and socket communication
- Template-based message validation

## Running Tests

### CLI
```bash
# Single test case
nosetests testcases/ats_88888888_read_CPU_temperature_demo_test.py -s --exe

# Test suite with full reporting
nosetests <suite_dir> -v -s --exe --with-id --with-xunit --xunit-file=result.xml --with-html-output

# Interactive CLI mode
python CLI.py -l
```

### GUI
```bash
python TestManager.py
```

## Configuration

`config.ini` sections:
- `[system]` — ATS directory, case directory, result directory paths
- `[serial]` — Serial port settings (COM ports for devices)
- `[robot]` / `[wifi]` — Device-specific serial config
- `[network]` — Router IP, SSH credentials (OpenWrt)
- `[app]` — Application credentials and tokens
- `[router_db]` — Router database IDs (family, user, device UUIDs)

## Code Style

### Naming
- **Classes**: PascalCase (`Test`, `Case`, `Suite`, `CommMethod`)
- **Methods/functions**: snake_case (`run_test()`, `case_pass()`)
- **Constants**: UPPER_SNAKE_CASE (`CASE_STATE`, `FOREGROUND_RED`)
- **Private methods**: double-underscore prefix (`__case_update()`)

### File headers
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""Module description
by Kobe Gong [date]
"""
```

### Python 2/3 compatibility
The codebase uses conditional imports for cross-version support:
```python
import sys
if sys.platform == 'linux':
    import configparser as ConfigParser
    import queue as Queue
else:
    import ConfigParser
    import Queue
```

### Indentation
4 spaces (PEP 8 standard).

## Key Patterns

- **Thread safety**: `@need_add_lock()` decorator for shared resources; `cprint_lock` for console output
- **Decorators**: `@register_caseid()` registers test case IDs for framework tracking
- **Communication**: Tests interact with devices via serial, socket, HTTP, SSH, and telnet — all abstracted in `connections/`
- **Protocol handling**: Custom binary protocols with CRC checksums, multi-frame assembly, state machines
- **Device simulation**: Simulators (`sim.py`, `dev_sim.py`, etc.) enable testing without physical hardware

## Dependencies

Install with:
```bash
pip install -r requirements.txt
```

Key packages: nose, pyserial, paramiko, requests, wxPython, colorama, xlwt, xmltodict, crcmod, Jinja2, Pillow, threadpool.

## Important Notes for AI Assistants

- **Hardware-dependent**: Many tests require physical serial devices or network-accessible routers. Device simulators can substitute.
- **Windows paths in config**: `config.ini` contains Windows paths (`C:\ATS\`). Adjust for Linux.
- **Chinese content**: Comments, UI labels, documentation, and some variable names are in Chinese.
- **No CI/CD**: No automated pipeline. Tests are run manually via CLI or GUI.
- **No linting/formatting tools**: No pylint, flake8, black, or pre-commit hooks are configured.
- **Large files**: `protocol/devices.py` (~51KB) and `APIs/common_methods.py` (~30KB) are the largest source files.
- **Backup files**: `protocol/devices_bak.py` is a copy of `devices.py` — avoid modifying it.

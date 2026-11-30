OpenBMCs are like onions. They have layers. Below are my fork’s changes in each, for tracking and upstreaming where appropriate.
My general philosophy is towards vanilla components and predictability/simplicity. So I pick the modern more supported fan control path. X86-power-control is a bit non-standard, but it *works* and I know that didn’t come easily. So far I’m hacking on little bits of redfish telemetry so far rather than switching to phosphor-state-machine.

Matching stock capabilities is nice to have, and a reference, but not a strong requirement IMHO since MegaRAC is not my favorite, and BIOS is clunky. Redfish support is my primary API target, even if curl is a lousy redfishtool. IPMI support is limited but I'm trying to improve it when convenient. Trying to integrate in incremental testable slices, so any change can be explainable and valued based on actual benefits, rather than just matching stock system.

## meta-gigabyte/meta-mc12-le0
upstream-focused board layer built by @jtru. He has done lots of foundational work and spelunking to make it a bootable system, testable, and expose resources.

### Cherrypicks from PR #3
* add the entity manager json definition (@alufers and @proxer05)
* add led group configuration (@proxer05)
* enable SEL logger (@proxer05) - the BIOS reads this for display (limited result granularity) - may not be worth keeping.
* reserve memory window for shared SMBIOS communication (@proxer05)

#### Reimplemented/refactored
* Internal ethernet/USB gadget for virtual redfish interface host <> BMC - with systemd handlers rather than polling
* capturing SMBIOS tables from host via shared memory push
* split SMBIOS trace into bringup layer component
* ingestion of SMBIOS into unified DIMM objects

#### Additions
* capturing BIOS configs and replying with them when sent to BMC via boot signaling and memory copy

#### Incomplete
* TODO: create and provide unique redfish service credentials to the BIOS, so it can manage the BMC from BIOS, and do this communication over link-local ethernet (There is also a host bootstrap feature in redfish spec, not building that for now.)
* TODO: docs/smbios-and-inventory.md + README - Docs are good, and were useful for understanding implementation, will need to revise the reflect the actual implementation, and assess what other practical needs there are.

#### No port planned, add if necessary:
* custom dev_id.json - some magic numbers and unclear current benefit. Solved BMC versioning by origin tag fetch instead. (below)
* Logging unhandled IPMI events - phosphor-ipmi-host/log-unhandled-ipmi.patch - Could be added to bringup, added a subset of that currently for SMBIOS implementation bringup
* USB bringup diagnostic capture - internal loopback interface already working

### Sensors
* Decode M.2 board temp sensor
* Decode expose voltage rails where we can determine and validate clear multiplier (others may want reflash to stock to compare values)

### Fans
* correct `entity-manager` fan mapping to match board ports
* fix fan mapping so automate fan control works, and references specific device paths.
* add generous sensor thresholds based on generic high limit temps and speed ranges for loud tiny 10k server fans
* Revise fan curves and temperatures to integrate more board sensors
* Dual zone thermals: cpu zone and board zone (combining CPU & board temp sensors) Different ramp for each category: targeting max relative to 90c CPU or 80c passive max temps.
* ensure fans have a safe fallback for startup, then spin down as sensors come online (wait for CPU temp)

### LEDs
* restore heartbeat functionality for BMC LED
* document and enable front bicolor status light on panel headers.

### Enumeration
* replace generic IPMI SDR table with static table of actual sensors, try to preserve original addressing. (mapping incomplete, still not exposing unverified voltage/current rail sensors.)

### Logging
* make x86 power controller log events to phosphor-logging
* make bmcweb/redfish refer to phosphor-logging and properly expose events.
* Log sensor/fan threshold assertions to phosphor-logging

### Maintainability/Velocity
* add shared build caching in the default local.conf, so most builds can be < 5 minutes
* bump web/redfish upload size to 65MB so FW upgrades work again.
* remove unnecessary Intel CPU service dependency
* Correct AMD/Ryzen driver KCONFIG flag, so it resolves and can at least be tested
* not code: fix build labels by fetching in board tags from official openBMC while in your forked repo
```
git fetch https://github.com/openbmc/openbmc.git 'refs/tags/*:refs/tags/*
```
* not-in-tree yet: helper script for making multiple build targets and distros. Especially helpful for fish-shell users (bitbake setup is all POSIX) and systems with generic paths (/home/user examples in packages look like build-path leakage if that’s also the actual home directory.)

### Security
* add a distribution variant (`bringup`) to hold extra testing and telemetry tools, without requiring them in the base build.
* prepare for ability to ship non-root, generic FW: dynamically provision non-root `admin` with EEPROM serial as first-use password like the stock MegaRAC account. Failure to configure should fail-open with console login available on UART, and admin account password fallback to default OpenBMC password.

### Maybe relevant beyond just meta-mc12-le0
* GIGABYTE/entity-manager: decode EEPROM and expose board SN, both physical OOB (dedicated, shared) interfaces etc. in Redfish. (could be valuable for general Gigabyte EEPROM decoding in entity-manager, which only covered the first MAC.)
* phosphor-ipmi-host: patch IPMI signaling so we remember state/flags and acknowledge changes from Linux kernel. Applicable to upstream fro platforms that also use the same onboard IPMI signal paths. Conformance fix, no identified impact aside from dmesg warnings. 5bed178a85552d352ee85beaa7d3482f49b684ea
* Gracefully handle new SEL entries when they have unmapped SDR errors/addresses, and preserve the message in a human-readable way in phosphor-logging/Redfish as well.

## meta-node804
A niche system-integration layer for a my system target: a quiet NAS in a SFF case node804. The chassis layer is incorrectly in top-level, not intended for upstream, but is a hobbyist example of how one might integrate it to a consumer device.

### Software Integration
* systemd service & script to read host-side sensors and push them to the BMC over ipmi or redfish into ExternalSensor devices defined in oBMC.

### Hardware Integration
* multi-zone fan policy to keep HDD cages, NVMe riser card, and motherboard chambers and NVME controllers quiet and in ideal ranges per device type.
* revised thresholds upper and lower limits and warnings for low-speed consumer fans, mapped to design ranges of the mix of fans in use. Allow for inconsistent readings as tach unreliable at low RPMs (see AMD example)
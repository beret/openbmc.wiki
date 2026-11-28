OpenBMCs are like onions. They have layers. Below are my fork’s changes in each, for tracking and upstreaming where appropriate.
My general philosophy is towards vanilla components and predictability/simplicity. So I pick the modern more supported fan control path. X86-power-control is a bit non-standard, but it *works* and I know that didn’t come easily. So far I’m hacking on little bits of redfish telemetry so far rather than switching to phosphor-state-machine.

Matching stock capabilities is nice to have, and a reference, but not a strong requirement since MegaRAC is not my favorite, and BIOS is old. IPMI support is limited, and redfish support is my primary API target, even if curl is a lousy redfishtool. Trying to integrate in incremental testable slices, so any change can be explainable and valued based on actual benefits, rather than just being like stock system.

## meta-gigabyte/meta-mc12-le0
upstream-focused board layer built by @jtru. He has done lots of foundational spelunking to make it a bootable system, testable, and expose resources.

* Fix eeprom reading to expose both dedicated and shared BMC interfaces (rather than only dedicated)
* correct entity-manager fan mapping to match board ports
* cherry-pick: add the entity manager json definition
* cherry-pick: add led group configuration
* restore heartbeat functionality for BMC LED, and document and enable front status light for panel headers.
* remove unnecessary Intel CPU service dependency
* fix build labels by fetching in board tags from official openBMC
* add generous sensor thresholds and alerting to redfish/phosphor based on generic high limit temps and speed ranges for loud tiny server fans
* revise fan curves and temperatures to integrate more board sensors. split as generic cpu zone and board zone (using CPU & other board temp sensors and targeting max relative to 90c CPU or 80c passive max temps.
* add m.2 board temp decoding, decode voltage rails where we can determine and validate clear multiplier, without reflashing to stock
* fix fan service mapping so it works/references actual device paths.
* ensure fans have a safe fallback for startup, then spin down as sensors come online (wait for CPU temp)
* replace generic IPMI SDR table with static table of actual sensors, try to preserve original addressing. (mapping incomplete, still not exposing unverified voltage/current rail sensors.
* cherry-pick: enable SEL logger - the BIOS polls this I guess?  (limited result granularity) - may not be worth keeping.
* make x86 power controller log events to phosphor-logging
* make bmcweb/redfish refer to phosphor-logging and properly expose events.
* correct AMD/Ryzen driver KCONFIG flag, so it resolves and can at least be tested.

### maintainability/velocity
* add shared build caching in the default local.conf, so most builds can be < 5 minutes
* bump web/redfish upload size so FW upgrades work again.
* not in tree yet: helper script for making multiple build targets and distros. Especially helpful for fish-shell users (bitbake setup is all POSIX) and systems with generic paths (/home/user examples in packages look like build-path leakage if that’s also the actual home directory.)

### security
* add a distribution variant (bringup) to hold extra testing and telemetry tools, without requiring them in the base build.
* prepare for ability to ship non-root, generic FW: dynamically provision non-root `admin` like the stock MegaRAC account.

### maybe relevant beyond just meta-mc12-le0
* decode EEPROM and expose board SN, both physical OOB (dedicated, shared) interfaces etc. in redfish. (could be valuable for general gigabyte eeprom decoding, which only covered the first MAC.)
* patch ipmi signaling so we remember state/flags and acknowledge changes from Linux kernel. Maybe applicable to upstream, but a compliance fix, not one with any identities impact aside from dmesg warnings. 5bed178a85552d352ee85beaa7d3482f49b684ea

## meta-node804
a niche system-integration layer for a my system target: a quiet NAS in a SFF case node804. The chassis layer is not intended for upstream, but is a hobbyist example of how one might integrate it to a consumer device.

### software integration
* systemd service & script to read host-side sensors and push them to the BMC over ipmi or redfish into ExternalSensor devices defined in oBMC.

### hardware integration
* multi-zone fan policy to keep HDD cages, NVMe riser card, and motherboard chambers and NVME controllers quiet and in ideal ranges per device type.
* revised thresholds upper and lower limits and warnings for low-speed consumer fans, mapped to design ranges of the mix of fans in use. Allow for inconsistent readings as tach unreliable at low RPMs (see AMD example)
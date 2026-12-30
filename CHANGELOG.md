Change log
-----------

# v9.4.9
## (2026-12-30)


<details>
<summary> Update layers/meta-balena to 9370f98a2c5d860fa59f7cefe36264ebe1392c7a [balena-renovate[bot]] </summary>

> ## meta-balena-9.4.9
> ### (Invalid date)
> 
> * tests/disk-watchdog: Disable test on device which does not include this component [Alexandru]
> 

</details>

# v9.4.8+rev1
## (2026-12-29)


<details>
<summary> Update balena-yocto-scripts to 0d6da848b46e1b399fc46fc5e0abfa4a50140166 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.45.4
> ### (2026-12-29)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.45.3
> ### (2026-12-28)
> 
> * Update aws/aws-cli to v2.44.9 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.45.2
> ### (2026-12-24)
> 
> * Update BALENA_CLI_VERSION to v26.1.1 [Kyle Harding]
> 

</details>

# v9.4.8
## (2026-12-29)


<details>
<summary> Update layers/meta-balena to 2d1e73a460b8ac2f9eb8afb529ce3a4f0fbdaa4e [balena-renovate[bot]] </summary>

> ## meta-balena-9.4.8
> ### (2026-12-29)
> 
> * fix verification of KERNEL_CERT during flashing [Yann CARDAILLAC]
> 
> ## meta-balena-9.4.7
> ### (2026-12-23)
> 
> * sanitize upgrade_available [Yann CARDAILLAC]
> 
> ## meta-balena-9.4.6
> ### (2026-12-22)
> 
> * fix kirstone exposure to cve-2026-13595 [Yann CARDAILLAC]
> 

</details>

# v9.4.5
## (2026-12-22)


<details>
<summary> Update layers/meta-balena to 19a92648fe89108270f96a9d50da5b423b57829b [balena-renovate[bot]] </summary>

> ## meta-balena-9.4.5
> ### (2026-12-21)
> 
> * tests: hup: join the previous release to a fleet [Alex Gonzalez]
> * rollback-clear-bootcount: drop the unused parse-bootloader source [Alex Gonzalez]
> * tests: anchor the rollback-health sed patterns in the smoke test [Alex Gonzalez]
> * tests: assert the extra-firmware module loads [Alex Gonzalez]
> * tests: os: connectivity: retry the interface lookup [Alex Gonzalez]
> * tests: add hostapp extension tests to the cloud suite [Alex Gonzalez]
> * tests: add extension hup tests from a previous release [Alex Gonzalez]
> * tests: add extension hup tests [Alex Gonzalez]
> 

</details>

# v9.4.4
## (2026-12-19)


<details>
<summary> Update layers/meta-balena to ab773028e8295a83e01e4bf2dec776f9f5b44632 [balena-renovate[bot]] </summary>

> ## meta-balena-9.4.4
> ### (2026-12-18)
> 
> * conf/distro: Add udev-extraconf to BAD_RECOMMENDATIONS [Alexandru Costache]
> 
> ## meta-balena-9.4.3
> ### (2026-12-16)
> 
> * Update balena-engine to mlkem768 version [Harald Fischer]
> 
> ## meta-balena-9.4.2
> ### (2026-12-16)
> 
> * test/os: Adapt Beaglebone overlay test to new way of loading dtb overlays [Florin Sarbu]
> 

</details>

# v9.4.1+rev6
## (2026-12-19)

* Update balena-os/github-workflows to ed39d5fa46412e4bfee86c0cdedd1ef4e698b377 [balena-renovate[bot]]

# v9.4.1+rev5
## (2026-12-18)


<details>
<summary> Update balena-yocto-scripts to 1ddf6d9da221f865cbd5c06316c102dc12d9c562 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.45.1
> ### (2026-12-18)
> 
> * yocto-build-deploy: Drop run scripts from build logs and check for the signing key [Kyle Harding]
> 

</details>

# v9.4.1+rev4
## (2026-12-18)

* Update layers/poky to 682da15addebe9292c26e9d0f3877fd2712fa7b5 [balena-renovate[bot]]

# v9.4.1+rev3
## (2026-12-18)


<details>
<summary> Update contracts to ea82246373e4e759b2e04f2d0507205f22a6e999 [balena-renovate[bot]] </summary>

> ## contracts-2.0.153
> ### (2026-12-15)
> 
> * hw.device-type: Add new public DT Forecr DSBOARD-ORNX Orin NX 16GB [Alexandru Costache]
> 

</details>

# v9.4.1+rev2
## (2026-12-17)


<details>
<summary> Update balena-yocto-scripts to 39f8e18ebeb07aa7a8dbcaaa48bf3e3ae053c44e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.45.0
> ### (2026-12-17)
> 
> * balena-api: use the v7 API translation everywhere [Alex Gonzalez]
> * yocto-build-deploy: keep the draft hostapp behind the keep-draft label [Alex Gonzalez]
> * yocto-build-deploy: update the ESR fleet tags only for final releases [Alex Gonzalez]
> * yocto-build-deploy: fail the cloud suite without a hostapp release id [Alex Gonzalez]
> * yocto-build-deploy: deploy a draft hostapp on pull requests [Alex Gonzalez]
> * yocto-build-deploy: detect ESR from the repo.yml marker [Alex Gonzalez]
> * yocto-build-deploy: encrypt the hostapp composition artifact [Alex Gonzalez]
> 

</details>

# v9.4.1+rev1
## (2026-12-16)

* Update layers/meta-openembedded to 4cfdccb464215941c86909ed2539908d6e264adb [balena-renovate[bot]]

# v9.4.1
## (2026-12-15)


<details>
<summary> Update layers/meta-balena to 1bd64da776ecd80a87e69dea03ab1c609d7346aa [balena-renovate[bot]] </summary>

> ## meta-balena-9.4.1
> ### (2026-12-15)
> 
> * os-helpers-fs: Fix typo in luks_parts_postmount_assert [Michal Toman]
> 
> ## meta-balena-9.4.0
> ### (2026-12-14)
> 
> * balena-audit-extension: add audit OS block [rahul-thakoor]
> 
> ## meta-balena-9.3.5
> ### (2026-12-10)
> 
> 
> <details>
> <summary> Update balena-supervisor to v20.1.2 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-20.1.2
>> #### (2026-12-10)
>> 
>> * Apply request scope to volumes removed by cleanup-volumes [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.1.1
>> #### (2026-12-09)
>> 
>> * Remove rslave propagation from ca-certificates feature mounts [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.1.0
>> #### (2026-12-04)
>> 
>> * Add io.balena.features.ca-certificates feature label [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-9.3.4
> ### (2026-12-08)
> 
> * os-helpers: safe-reboot: read every override lock form [Alex Gonzalez]
> 

</details>

# v9.3.3+rev2
## (2026-12-08)

* workflows: enable workflow call trigger [Ryan Cooke]

# v9.3.3+rev1
## (2026-12-08)


<details>
<summary> Update balena-yocto-scripts to bb941fbbf81d3a4dd1837ff211e7bfcb6e737741 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.44.11
> ### (2026-12-07)
> 
> * Update js-yaml to v5 [balena-renovate[bot]]
> 

</details>

# v9.3.3
## (2026-12-05)


<details>
<summary> Update layers/meta-balena to 01c6d915780f5c0ced447a3b24ded5a60a436329 [balena-renovate[bot]] </summary>

> ## meta-balena-9.3.3
> ### (2026-12-05)
> 
> * initrdscripts: remove clk_ and pd_ignore_unused params before kexec [Michal Toman]
> * hup-hooks: reset bootcount after updating the balena bootloader [Michal Toman]
> 
> ## meta-balena-9.3.2
> ### (2026-12-04)
> 
> * classes/resin-u-boot: Fix the crc32 command for Yocto 5.1 and U-Boot [guille-vega]
> * classes/image_types_balena: Define a conversion command for sig [guille-vega]
> * initramfs-framework, resin-init-flasher: Depend on libdevmapper [guille-vega]
> * os-helpers-fs: Accept version 3 of the device-mapper udev rules [guille-vega]
> * initramfs-framework: Keep the /run mounted by init in prepare [guille-vega]
> 
> ## meta-balena-9.3.1
> ### (2026-12-03)
> 
> * tests: cloud: remove wait for supervisor to be healthy again [Ryan Cooke]
> 
> ## meta-balena-9.3.0
> ### (2026-12-03)
> 
> 
> <details>
> <summary> Update balena-supervisor to v20 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-20.0.14
>> #### (2026-12-01)
>> 
>> * Fix purge or restart failing when another one pre-empts it [Sam Duffield]
>> 
>> ### balena-supervisor-20.0.13
>> #### (2026-12-01)
>> 
>> * Only report device tags after provisioning [Felipe Lalanne]
>> * Reject POST /v1/update before the device is provisioned [Felipe Lalanne]
>> * Do not stream logs to the API before provisioning [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.0.12
>> #### (Invalid date)
>> 
>> * Do not treat 304 as errors when no cache is available [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.0.11
>> #### (2026-11-25)
>> 
>> * Remove unused target state check when pinning device [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.0.10
>> #### (2026-11-24)
>> 
>> * Remove locks before fully deleting the app [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.0.9
>> #### (2026-11-16)
>> 
>> * Fix force placement in host-config API docs [Christina Ying Wang]
>> 
>> ### balena-supervisor-20.0.8
>> #### (2026-11-11)
>> 
>> * Update helios to v0.29.13 [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.0.7
>> #### (2026-11-09)
>> 
>> * Add IOT-GATE-RPI5 to RPi variants [Alexandru Costache]
>> 
>> ### balena-supervisor-20.0.6
>> #### (2026-11-04)
>> 
>> * firewall: only filter DNATed and direct traffic to the relay port [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.0.5
>> #### (2026-11-04)
>> 
>> * Take the update lock before a hand-over [Niels Vanmassenhove]
>> 
>> ### balena-supervisor-20.0.4
>> #### (2026-11-03)
>> 
>> * Tolerate the same-name rename error instead of inspecting first [Niels Vanmassenhove]
>> * Skip the handover rename when the container already has the old name [Niels Vanmassenhove]
>> 
>> ### balena-supervisor-20.0.3
>> #### (2026-10-23)
>> 
>> * Use custom SSL_CERT_DIR to ensure emudhra patch is used [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.0.2
>> #### (2026-10-22)
>> 
>> * Restore device-mapper in supervisor runtime image [Christina Ying Wang]
>> 
>> ### balena-supervisor-20.0.1
>> #### (2026-10-22)
>> 
>> * Use patched ca-certificates for supervisor base image [Felipe Lalanne]
>> * Update helios to v0.29.5 [Felipe Lalanne]
>> 
>> ### balena-supervisor-20.0.0
>> #### (2026-10-20)
>> 
>> * Use helios to v0.29.1 [Felipe Lalanne]
>> * Restrict system services capabilities [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.3.4
>> #### (2026-10-14)
>> 
>> * Camel case healthcheck keys when processing composition [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.3.3
>> #### (2026-10-13)
>> 
>> * Wait for the handover-complete signal before killing the old service [Niels Vanmassenhove]
>> 
>> ### balena-supervisor-19.3.2
>> #### (2026-10-07)
>> 
>> * Ensure supervisor0 interface is available before starting API [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.3.1
>> #### (Invalid date)
>> 
>> * Don't fail the state transition when a dead container is already gone [Chase Busacker]
>> 
>> ### balena-supervisor-19.3.0
>> #### (2026-09-29)
>> 
>> * Add support for the compose annotations field [Shaun Mulligan]
>> * Add support for the compose runtime field [Shaun Mulligan]
>> 
>> ### balena-supervisor-19.2.1
>> #### (2026-09-22)
>> 
>> * Allow custom configuration for Compulab EdgeAI Orin NX 16GB [Alexandru Costache]
>> 
>> ### balena-supervisor-19.2.0
>> #### (2026-09-17)
>> 
>> * Allow compose bind mounts for host paths under /tmp [Shaun Mulligan]
>> * Centralise the supervisor host /tmp directory [Shaun Mulligan]
>> 
>> ### balena-supervisor-19.1.4
>> #### (2026-09-09)
>> 
>> * Allow custom configuration for Jetson AGX Thor Developer Kit [Alexandru Costache]
>> 
>> ### balena-supervisor-19.1.3
>> #### (2026-08-27)
>> 
>> * Detect stale image entries when a service is rebuilt under the same name [Chase Busacker]
>> * Fix markAsSupervised() upserting a new image row on every rebuild [Chase Busacker]
>> 
>> ### balena-supervisor-19.1.2
>> #### (2026-08-26)
>> 
>> * Migrate Flowzone caller off pull_request_target [Christina Ying Wang]
>> 
>> ### balena-supervisor-19.1.1
>> #### (2026-08-26)
>> 
>> * Make the default network config-only for none networking too [Christina Ying Wang]
>> 
>> ### balena-supervisor-19.1.0
>> #### (2026-08-25)
>> 
>> * Update helios to v0.26.3 [Felipe Lalanne]
>> * Support unix sockets for api endpoint [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.0.11
>> #### (2026-08-24)
>> 
>> * Revert "Migrate Flowzone caller off pull_request_target" [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.0.10
>> #### (2026-08-24)
>> 
>> * Use the 10.114.105.x subnet for supervisor services [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.0.9
>> #### (2026-08-23)
>> 
>> * Migrate Flowzone caller off pull_request_target [Christina Ying Wang]
>> 
>> ### balena-supervisor-19.0.8
>> #### (2026-08-11)
>> 
>> * compose: do not sweep overlay extension volumes [Alex Gonzalez]
>> * compose: only treat appId-prefixed volumes as supervisor-managed [Alex Gonzalez]
>> 
>> ### balena-supervisor-19.0.7
>> #### (2026-08-10)
>> 
>> * fix documentation GET host-config json [Yann CARDAILLAC]
>> 
>> ### balena-supervisor-19.0.6
>> #### (2026-08-10)
>> 
>> * Update debian docker image dependency to stable-slim [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.0.5
>> #### (2026-08-05)
>> 
>> * Update helios to v0.25.28 [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.0.4
>> #### (2026-08-01)
>> 
>> * Add kill step for handover services without target [Felipe Lalanne]
>> * Write regression test for interrupted handover issue [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.0.3
>> #### (Invalid date)
>> 
>> * Use `/tmp` as host runtime dir [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.0.2
>> #### (2026-07-29)
>> 
>> * Set core-next restart policy to always [Felipe Lalanne]
>> * Do not send socat logs to the API [Felipe Lalanne]
>> * Update helios to 0.25.26 [Felipe Lalanne]
>> 
>> ### balena-supervisor-19.0.1
>> #### (2026-07-27)
>> 
>> * Update helios to v0.25.24 [Ken Bannister]
>> 
>> ### balena-supervisor-19.0.0
>> #### (2026-07-20)
>> 
>> * Allow to configure logging per service with `BALENA_LOGS_LEVEL` env var [Felipe Lalanne]
>> * Add `core-next` and `service-relay` services to composition. [Felipe Lalanne]
>> * Remove the uninstall of helios overrides [Felipe Lalanne]
>> 
> 
> </details>
> 
> * abroot: validate the slot and boot count read from the bootenv [Alex Gonzalez]
> 
> ## meta-balena-9.2.0
> ### (Invalid date)
> 
> * use CONFIG_TEST_FIRMWARE to test extra firmware feature [Yann CARDAILLAC]
> * allows secureboot to use extra-firmware feature [Yann CARDAILLAC]
> * extra firmware respects the interface with the supervisor and is sanitized [Yann CARDAILLAC]
> 
> ## meta-balena-9.1.6
> ### (2026-11-29)
> 
> * hostapp: Narrow the manifest and SBOM asset globs [Kyle Harding]
> * hostapp: Drop the rpi-eeprom secure-boot-lock asset [Kyle Harding]
> 
> ## meta-balena-9.1.5
> ### (2026-11-28)
> 
> * hostapp-update-hooks: replace rollback identification with variable [Alex Gonzalez]
> * tests: hup: capture hostapp-update stderr in the log [Alex Gonzalez]
> 
> ## meta-balena-9.1.4
> ### (2026-11-28)
> 
> * balena-image-initramfs: Double the size of the initramfs [Florin Sarbu]
> 
> ## meta-balena-9.1.3
> ### (2026-11-27)
> 
> * tests: cloud: wait for supervisor to be stable [Ryan Cooke]
> 
> ## meta-balena-9.1.2
> ### (2026-11-25)
> 
> * tests: chrony: Check sync status via chronyc instead of timedatectl [Florin Sarbu]
> 

</details>

# v9.1.1+rev14
## (2026-12-04)

* Update layers/poky to 0096c7084e2bcfb9f136e827a7fe94920744ac6a [balena-renovate[bot]]

# v9.1.1+rev13
## (2026-12-04)


<details>
<summary> Update balena-yocto-scripts to 763a402476ad3c66628e43c4982a30a39ce7a8aa [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.44.10
> ### (2026-12-03)
> 
> * Update @balena/contrato to ^0.18.5 [guille-vega]
> 
> ## balena-yocto-scripts-1.44.9
> ### (2026-12-02)
> 
> * Update balena-io/balena-cli to v25.3.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.44.8
> ### (2026-12-02)
> 
> * Update fs-extra to v11 [balena-renovate[bot]]
> 

</details>

# v9.1.1+rev12
## (2026-12-02)


<details>
<summary> Update balena-yocto-scripts to 4e192e912a97f1d87a7a3bb92697898e7d81b878 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.44.7
> ### (2026-12-02)
> 
> * Update balena-io/balena-cli to v25.2.46 [balena-renovate[bot]]
> 

</details>

# v9.1.1+rev11
## (2026-11-30)


<details>
<summary> Update balena-yocto-scripts to 7a8c2e5810a4ae24911c5324ba8f82c6a90dd8d4 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.44.6
> ### (Invalid date)
> 
> * Update @balena/contrato to ^0.18.0 [balena-renovate[bot]]
> 

</details>

# v9.1.1+rev10
## (2026-11-30)


<details>
<summary> Update balena-yocto-scripts to d747b3b055f7db08aca18af0ad0eed9a3443e9f8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.44.5
> ### (2026-11-27)
> 
> * Change CLI channel to os-profiles-with-runtimes [Kyle Harding]
> 

</details>

# v9.1.1+rev9
## (2026-11-27)


<details>
<summary> Update balena-yocto-scripts to 067c1a2c06ecae0f26e5ffe2e10b17f9485b5bb9 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.44.4
> ### (2026-11-27)
> 
> * Update ubuntu:22.04 Docker digest to b000e69 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.44.3
> ### (2026-11-27)
> 
> * Update coffee-script to ~1.12.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.44.2
> ### (2026-11-26)
> 
> * Update balena-io/balena-cli to v25.2.44 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.44.1
> ### (2026-11-26)
> 
> * yocto-build-deploy: fail when the hostapp release lookup finds nothing [Alex Gonzalez]
> * yocto-build-deploy: stage kernel headers in the extension suites [Alex Gonzalez]
> * yocto-build-deploy: pass the hostapp release ids to the cloud suite [Alex Gonzalez]
> * yocto-build-deploy: stage extension images for the hup suite [Alex Gonzalez]
> 

</details>

# v9.1.1+rev8
## (2026-11-25)

* Update layers/meta-freescale to 945dcd1c0c8684e6482cbf44c6b52be3c1c9ef87 [balena-renovate[bot]]

# v9.1.1+rev7
## (2026-11-25)

* Install the bootloader in the root filesystem [guille-vega]

# v9.1.1+rev6
## (2026-11-24)


<details>
<summary> Update balena-yocto-scripts to ac62fde95212b8eb2c40b385b530fefbd765846f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.44.0
> ### (2026-11-24)
> 
> * yocto-build-deploy: Attach all service assets under flat keys [Kyle Harding]
> 

</details>

# v9.1.1+rev5
## (2026-11-24)

* Update layers/meta-openembedded to 96c2c78e13ff1b954715ff3c6d26bddd50a02509 [balena-renovate[bot]]

# v9.1.1+rev4
## (2026-11-23)


<details>
<summary> Update balena-yocto-scripts to ff4bd1ead1e0ae80007c5fa7edc695d91e3974c2 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.43.2
> ### (2026-11-20)
> 
> * Update aws/aws-cli to v2.41.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.43.1
> ### (2026-11-20)
> 
> * Update ubuntu:22.04 Docker digest to f64b2ff [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.43.0
> ### (2026-11-19)
> 
> * yocto-build-deploy: Build hostapp and extensions in one bitbake invocation [Kyle Harding]
> * yocto-build-deploy: Match built images to services by name [Kyle Harding]
> 

</details>

# v9.1.1+rev3
## (2026-11-21)

* Update balena-os/github-workflows to ab3dfdb723d81d9f3c25b67fee68a74eeb9ac48b [balena-renovate[bot]]

# v9.1.1+rev2
## (2026-11-19)

* Backport fix for CVE-2026-98432 to linux-compulab [Ryan Cooke]

# v9.1.1+rev1
## (2026-11-19)

* Update layers/meta-freescale to 44fb1b899a0405586f576a9ab21c7fe4bc5234c0 [balena-renovate[bot]]

# v9.1.1
## (2026-11-19)


<details>
<summary> Update layers/meta-balena to e5ab77289dba2ed27e48b92958c0fd323916d697 [balena-renovate[bot]] </summary>

> ## meta-balena-9.1.1
> ### (2026-11-18)
> 
> * tests/os: Detach recover-sshd-socket connections from the SSH session [guille-vega]
> * tests/cloud: Restart the os-config timer instead of changing the clock [guille-vega]
> * tests/os: Detach the safe-reboot lock holder from the SSH session [guille-vega]
> 
> <details>
> <summary> Update tests/leviathan digest to e50cc2b [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.135
>> #### (2026-11-13)
>> 
>> * core: worker: Keep the DUT port forwards alive [guille-vega]
>> * core: utils: Keep SSH sessions through the proxy alive [guille-vega]
>> 
> 
> </details>
> 
> 

</details>

# v9.1.0+rev2
## (2026-11-19)


<details>
<summary> Update balena-yocto-scripts to 748e807bac710fad9771c25caab88bca8088a14b [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.20
> ### (2026-11-18)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.42.19
> ### (2026-11-18)
> 
> * hostapp-deploy: Stop depending on s3-deploy [Kyle Harding]
> 
> ## balena-yocto-scripts-1.42.18
> ### (2026-11-13)
> 
> * build/barys: Follow symlinks when looking for conf sample files [Florin Sarbu]
> 

</details>

# v9.1.0+rev1
## (2026-11-17)


<details>
<summary> Update contracts to d3c1db43a35fd33802623d0f30acfb2f0bf095e2 [balena-renovate[bot]] </summary>

> ## contracts-2.0.152
> ### (2026-11-17)
> 
> * Mark revpi-connect-4 and revpi-connect-s as legacy [Nicolai Buchwitz]
> 

</details>

# v9.1.0
## (2026-11-13)


<details>
<summary> Update layers/meta-balena to 6ce4cc6078d2f518a7141afc18f1a131d61e9da6 [balena-renovate[bot]] </summary>

> ## meta-balena-9.1.0
> ### (2026-11-13)
> 
> * kirkstone: perf: build without libtraceevent [Alex Gonzalez]
> * docs: document the kernel recipe split for extension kernels [Alex Gonzalez]
> * kernel-devsrc: build and test headers for the extension kernel [Alex Gonzalez]
> * kernel-extension: stage the extension kernel in work-shared [Alex Gonzalez]
> * kernel-extension: run depmod against the extension System.map [Alex Gonzalez]
> * kernel-balena-override: append to CONFIG_LSM from a variable [Alex Gonzalez]
> * mobynit: update to v1.3.0 [Alex Gonzalez]
> * balena-extension-runtime: update to v2.0.2 [Alex Gonzalez]
> 
> ## meta-balena-9.0.7
> ### (2026-11-12)
> 
> * systemd: break unit ordering loop cycle [Alex Gonzalez]
> * test: add systemd unit ordering check [Alex Gonzalez]
> 

</details>

# v9.0.6+rev2
## (2026-11-11)

* Update layers/poky to 6b7c1066f778db5a6b3e35400617b10342988fa8 [balena-renovate[bot]]

# v9.0.6+rev1
## (2026-11-10)

* Update layers/meta-freescale to 950c3c516e15e98f27e4d70df646c2b06ec7c914 [balena-renovate[bot]]

# v9.0.6
## (2026-11-09)


<details>
<summary> Update layers/meta-balena to 48184b689a43b762c5eea6efbc16b018eed70839 [balena-renovate[bot]] </summary>

> ## meta-balena-9.0.6
> ### (2026-11-09)
> 
> * tests: os: config-json: use the shared journal helper [Alex Gonzalez]
> * dnsmasq: move the settings to a conf.d drop-in [Alex Gonzalez]
> 

</details>

# v9.0.5+rev2
## (2026-11-08)

* Remove the unused Compulab cl-* tools [guille-vega]
* Carry over the balena branch kernel fixes [guille-vega]
* Update the templates path used by CI [guille-vega]
* Build target code optimizing for size [guille-vega]
* Link with 4K max page size to avoid ELF padding [guille-vega]
* Install the renamed SDMA firmware package [guille-vega]
* Fix firmware-nxp-wifi packaging [guille-vega]
* Don't package unused imx-boot images [guille-vega]
* Pin u-boot-compulab and fix env_mmc_erase [guille-vega]
* Disable unused media drivers in the kernel [guille-vega]
* Update linux-compulab to 6.6.3 [guille-vega]
* Update linux-balena-bootloader to 6.6.3 [guille-vega]
* Make meta-balena-imx8mm compatible with scarthgap [guille-vega]
* Move the build templates to conf/templates [guille-vega]
* Build with yocto-scarthgap [guille-vega]
* Update the Yocto layers to scarthgap [guille-vega]

# v9.0.5+rev1
## (2026-11-06)


<details>
<summary> Update contracts to 17d87d30099bcc7bbd457488c19e626dd658ac97 [balena-renovate[bot]] </summary>

> ## contracts-2.0.151
> ### (2026-11-03)
> 
> * hw.device-type: Add new device-type - Compulab IOT-GATE-RPI5 [Alexandru Costache]
> 

</details>

# v9.0.5
## (2026-11-06)


<details>
<summary> Update layers/meta-balena to a89848c3869823b40be382158dc4ad3ac1ab20c4 [balena-renovate[bot]] </summary>

> ## meta-balena-9.0.5
> ### (2026-11-05)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 2444d08 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.134
>> #### (2026-11-05)
>> 
>> * core/contracts: Update to v2.0.151 [Alexandru Costache]
>> 
> 
> </details>
> 
> 

</details>

# v9.0.4+rev1
## (2026-10-29)

* Update layers/meta-freescale to abc1eb8d4c792b64af590424574cbe91098f622e [balena-renovate[bot]]

# v9.0.4
## (2026-10-29)


<details>
<summary> Update layers/meta-balena to bcf48b44f9a35603274e06a2c663ddc5716d9d72 [balena-renovate[bot]] </summary>

> ## meta-balena-9.0.4
> ### (2026-10-29)
> 
> * balena-os.inc: Derive the board VERSION path from COREBASE [Alex Gonzalez]
> 

</details>

# v9.0.3
## (2026-10-22)


<details>
<summary> Update layers/meta-balena to 7f1a0e5c983a45cea4a4aad23c56134e3a3cea2f [balena-renovate[bot]] </summary>

> ## meta-balena-9.0.3
> ### (2026-10-22)
> 
> * start-balena-supervisor: Trust the hostOS CA bundle [Shaun Mulligan]
> 

</details>

# v9.0.2
## (2026-10-21)


<details>
<summary> Update layers/meta-balena to 16e45e384145977bf3ea1c70947238f41f9e4c7f [balena-renovate[bot]] </summary>

> ## meta-balena-9.0.2
> ### (2026-10-21)
> 
> * extract-balena-ca: Rebuild the CA bundle when its inputs change [Kyle Harding]
> * ca-certificates: Distrust roots chaining to compromised eMudhra CAs [Kyle Harding]
> 
> ## meta-balena-9.0.1
> ### (2026-10-20)
> 
> * redsocks: Fix segfault on startup with 64-bit time_t [guille-vega]
> 

</details>

# v9.0.0+rev1
## (2026-10-17)

* Update balena-os/github-workflows to 75f1aaba4ccc7f4b0370c16a779a7113cc2bc596 [balena-renovate[bot]]

# v9.0.0
## (2026-10-16)


<details>
<summary> Update layers/meta-balena to 0bef00cc5172f3252d07d04943cf835b10b1fc96 [balena-renovate[bot]] </summary>

> ## meta-balena-9.0.0
> ### (2026-10-16)
> 
> * rollback-health: stop ordering after balena.service [Alex Gonzalez]
> * kexec: strip every inherited balena_kernel_abi token [Alex Gonzalez]
> * initrdscripts: reject a malformed kernel override ABI [Alex Gonzalez]
> * balena-extension-runtime to v2.0.1 [Alex Gonzalez]
> * Update mobynit to v1.2.0 [Alex Gonzalez]
> * docs: add host extensions development [Alex Gonzalez]
> * kernel-override-hooks: move activation into the extension runtime [Alex Gonzalez]
> * kexec: do not boot an override no extension claims [Alex Gonzalez]
> * balena-rollback: validate a kernel override armed by an extension [Alex Gonzalez]
> * balena-rollback: record the ABI a rollback rejected [Alex Gonzalez]
> * os-helpers-bootenv: withdraw a committed override from every slot [Alex Gonzalez]
> * balena: order the engine after the boot partition mounts [Alex Gonzalez]
> * balena-rollback: write the boot environment through os-helpers [Alex Gonzalez]
> * hostapp-update-hooks: write the bootenv through os-helpers [Alex Gonzalez]
> * os-helpers-bootloader-config: write the bootenv in place [Alex Gonzalez]
> * os-helpers-bootenv: serialise the block writers on a lock [Alex Gonzalez]
> * hostapp-update-hooks: do not let one commit hook cancel the rest [Alex Gonzalez]
> * balena-tracing-extension: add tracing extension [Alex Gonzalez]
> * balena-ebpf-extension: add recipe for ebpf hostapp extension [Alex Gonzalez]
> * classes: add shared hostapp extensions support [Alex Gonzalez]
> 

</details>

# v8.0.15
## (2026-10-15)


<details>
<summary> Update layers/meta-balena to 52f083b4e98caa4d6ed35ec75c6bfc20fe84a466 [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.15
> ### (2026-10-15)
> 
> * classes/balena-bootloader: Don't include SDMA driver [Alexandru Costache]
> 

</details>

# v8.0.14+rev1
## (2026-10-14)


<details>
<summary> Update balena-yocto-scripts to 436cae1eb39b15b2c74bac1450162eba0855eb0d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.17
> ### (2026-10-13)
> 
> * hostapp-composition(overlays): extend schema to check for runtime [Alex Gonzalez]
> 

</details>

# v8.0.14
## (2026-10-13)


<details>
<summary> Update layers/meta-balena to be8adc6aa97c0ade2ae77f5034e2f8f5f2dc5754 [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.14
> ### (2026-10-01)
> 
> * os-extra-firmware.service: use bash instead of sh [guille-vega]
> 

</details>

# v8.0.13+rev3
## (2026-10-13)


<details>
<summary> Update balena-yocto-scripts to f493532250022bcf723bddd055c3c8cb770ae649 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.16
> ### (2026-10-02)
> 
> * Update ubuntu:22.04 Docker digest to b8b6ee6 [balena-renovate[bot]]
> 

</details>

# v8.0.13+rev2
## (2026-09-28)

* Use abroot script from meta-balena [Alexandru Costache]

# v8.0.13+rev1
## (2026-09-26)

* Update layers/meta-freescale-distro to ae3854f4cb08bcdd5fd3526d4f5ba417980c2066 [balena-renovate[bot]]

# v8.0.13
## (2026-09-25)


<details>
<summary> Update layers/meta-balena to cb154545ef42d3f53209032a3228d64403ef0b5f [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.13
> ### (2026-09-25)
> 
> * renovate: Use minor change-type for supervisor major updates [Kyle Harding]
> 

</details>

# v8.0.12
## (2026-09-23)


<details>
<summary> Update layers/meta-balena to 42faaf80c787ecc9e680c413a285224261b42f23 [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.12
> ### (2026-09-23)
> 
> * kernel-balena.bbclass: Add aufs patches for 6.18 kernels [Florin Sarbu]
> 

</details>

# v8.0.11+rev1
## (2026-09-22)


<details>
<summary> Update contracts to 3b3e3a334e5aa3f67b99ee900b2d738f2fcf8574 [balena-renovate[bot]] </summary>

> ## contracts-2.0.150
> ### (2026-09-16)
> 
> * edgeai-orn-nx: Add contract for new public device-type [Alexandru Costache]
> * hw.device-type: Re-word provisioning instructions for Orin and Thor boards [Alexandru Costache]
> 

</details>

# v8.0.11
## (2026-09-22)


<details>
<summary> Update layers/meta-balena to f4c04af13a62af042062c35ed6f4c84534d82cf8 [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.11
> ### (2026-09-22)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to bac9173 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.133
>> #### (2026-09-22)
>> 
>> * core/contracts: Update to v2.0.150 [Alexandru Costache]
>> 
> 
> </details>
> 
> 

</details>

# v8.0.10+rev1
## (2026-09-15)


<details>
<summary> Update balena-yocto-scripts to eb75d8880e97fc8e847fa27f329d70a87d182187 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.15
> ### (2026-09-15)
> 
> * Update actions/download-artifact action to v8 [balena-renovate[bot]]
> 

</details>

# v8.0.10
## (2026-09-15)


<details>
<summary> Update layers/meta-balena to 84a61cce6adbcb6bfe05cf08a96f6fe415359104 [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.10
> ### (2026-09-11)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 466e576 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.132
>> #### (2026-09-02)
>> 
>> * Update Node.js [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v8.0.9+rev1
## (2026-09-15)


<details>
<summary> Update balena-yocto-scripts to cfcaee3d08296635a74f3841839401afa0298e01 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.14
> ### (2026-09-14)
> 
> * Fix ESR tagging step [Ryan Cooke]
> 

</details>

# v8.0.9
## (2026-09-07)


<details>
<summary> Update layers/meta-balena to 52a7cea12239941bcf068a78c960e11093db289c [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.9
> ### (2026-09-07)
> 
> * kernel-headers-test: Pin apt to the snapshot archive [Kyle Harding]
> * kernel-headers-test: Replace deprecated balenalib base with debian:bullseye [Kyle Harding]
> * .gitmodules: Declare a branch for every submodule [Kyle Harding]
> 
> ## meta-balena-8.0.8
> ### (2026-09-03)
> 
> * docs: Fix obsolete link to application update locking documentation [Ken Bannister]
> 
> ## meta-balena-8.0.7
> ### (2026-09-03)
> 
> * initrdscripts: more robustness looking for active root [Michal Toman]
> 
> ## meta-balena-8.0.6
> ### (2026-09-02)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to a0fb22f [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.131
>> #### (2026-09-01)
>> 
>> * Update actions/checkout action to v7 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.130
>> #### (2026-09-01)
>> 
>> * Update balena-io/balena-cli to v25.2.6 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.129
>> #### (2026-09-01)
>> 
>> * Update debian:bullseye-slim Docker digest to e5b6442 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.128
>> #### (2026-09-01)
>> 
>> * Update flowzonify to v0.4.2 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.127
>> #### (2026-09-01)
>> 
>> * Update core/contracts digest to 93b3001 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.126
>> #### (2026-09-01)
>> 
>> * Update GitHub Actions [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.125
>> #### (2026-09-01)
>> 
>> * Update docker/dockerfile:1 Docker digest to ecfaec9 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v8.0.5+rev1
## (2026-09-04)


<details>
<summary> Update balena-yocto-scripts to e040066f030e2ba6577fe9bc481c22e614ec336a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.13
> ### (2026-09-03)
> 
> * yocto-build-deploy: Use authenticated user to update submodules [Kyle Harding]
> 
> ## balena-yocto-scripts-1.42.12
> ### (2026-09-02)
> 
> * Update actions/upload-artifact action to v7 [balena-renovate[bot]]
> 

</details>

# v8.0.5
## (2026-09-01)


<details>
<summary> Update layers/meta-balena to 179cf40b4211e358b5daa3703112d7034cffbc23 [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.5
> ### (2026-09-01)
> 
> * Update flowzonify to v0.4.2 [balena-renovate[bot]]
> 

</details>

# v8.0.4+rev7
## (2026-08-31)

* Update balena-os/github-workflows to 08a88ee3ca2a070d59140fa334be2784f17918e0 [balena-renovate[bot]]

# v8.0.4+rev6
## (2026-08-31)


<details>
<summary> Update contracts to 93b30010e7441051d361fa319a6e395f5a3c94f4 [balena-renovate[bot]] </summary>

> ## contracts-2.0.149
> ### (2026-08-28)
> 
> * revpi-connect-4: remove led [Alex Gonzalez]
> 

</details>

# v8.0.4+rev5
## (2026-08-30)


<details>
<summary> Update balena-yocto-scripts to 8010de2389711c1358480d87ca5b5540b6e60501 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.11
> ### (Invalid date)
> 
> * Update GitHub Actions [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.42.10
> ### (2026-08-28)
> 
> * Update aws/aws-cli to v2.36.33 [balena-renovate[bot]]
> 

</details>

# v8.0.4+rev4
## (2026-08-28)


<details>
<summary> Update balena-yocto-scripts to fc3a49a7957b21a8a4f1f419b2d047c502080cd9 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.9
> ### (2026-08-28)
> 
> * Update flowzonify to v0.4.2 [balena-renovate[bot]]
> 

</details>

# v8.0.4+rev3
## (2026-08-27)


<details>
<summary> Update contracts to 7314bbfc3bf44b0499093f04bdab21d22e46cc5e [balena-renovate[bot]] </summary>

> ## contracts-2.0.148
> ### (2026-08-24)
> 
> * hw.device-type: Update Orin boards L4T version to 39.2.0 [Alexandru Costache]
> 

</details>

# v8.0.4+rev2
## (2026-08-27)

* u-boot-scr: Fix block count calculation [Kirill Kapranov]

# v8.0.4+rev1
## (2026-08-27)

* Update flowzonify to 0.4.1 [balena-renovate[bot]]

# v8.0.4
## (2026-08-27)


<details>
<summary> Update layers/meta-balena to ffa8bb2d616eeca2d95de130933b1177268686ec [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.4
> ### (2026-08-26)
> 
> * hostapp.yml: Set network_mode none on the hostapp service [Christina Ying Wang]
> 
> ## meta-balena-8.0.3
> ### (2026-08-24)
> 
> * balena-bootloader.bbclass: Move common bits from devices to class [Michal Toman]
> 

</details>

# v8.0.2
## (2026-08-22)


<details>
<summary> Update layers/meta-balena to f3ee62082eb6ff27aeb4638456209cb13518a82e [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.2
> ### (2026-08-21)
> 
> * distro:balena-os.inc: Remove gobject-introspection-data from DISTRO_FEATURES [Florin Sarbu]
> 

</details>

# v8.0.1
## (2026-08-21)


<details>
<summary> Update layers/meta-balena to 362e27ca6a40dacf7a696456136e1fe52b29a7c1 [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.1
> ### (2026-08-20)
> 
> * balena: use AtomicWriteFile to save volume options [Kyle Harding]
> 

</details>

# v8.0.0+rev1
## (2026-08-20)


<details>
<summary> Update balena-yocto-scripts to 6ea43b88e510d849952538fb77a60544fbfc3b77 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.8
> ### (2026-08-20)
> 
> * Update balena-io/upload-balena-release-asset action to v0.2.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.42.7
> ### (2026-08-19)
> 
> * Update lodash to v4.18.1 [SECURITY] [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.42.6
> ### (2026-08-19)
> 
> * Update actions/github-script action to v9 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.42.5
> ### (2026-08-19)
> 
> * yocto-build-deploy: Drop container-path license symlinks before upload [Kyle Harding]
> 

</details>

# v8.0.0
## (2026-08-20)


<details>
<summary> Update layers/meta-balena to 9c83231c087d0ff78b943765551e2f061e0e9f72 [balena-renovate[bot]] </summary>

> ## meta-balena-8.0.0
> ### (2026-08-17)
> 
> * image_types_balena: force 4K block size for resin-state ext4 [guille-vega]
> * Increase default boot, root and state partition sizes [guille-vega]
> 
> ## meta-balena-7.9.6
> ### (2026-08-17)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4ae6a0e [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.124
>> #### (2026-08-15)
>> 
>> * Update debian:bullseye-slim Docker digest to f313b4b [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.123
>> #### (2026-08-15)
>> 
>> * Update core/contracts digest to 410a252 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.122
>> #### (2026-08-15)
>> 
>> * Update alpine Docker tag to v3.24.1 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.121
>> #### (2026-08-14)
>> 
>> * Core: worker: fix error with custom DT [Ryan Cooke]
>> 
> 
> </details>
> 
> 

</details>

# v7.9.5
## (2026-08-16)


<details>
<summary> Update layers/meta-balena to 194937b6aad270584f4be32ceb13c3b0454907e8 [balena-renovate[bot]] </summary>

> ## meta-balena-7.9.5
> ### (2026-08-16)
> 
> * workflows: Pin yocto-scripts submodule to master [Kyle Harding]
> 

</details>

# v7.9.4+rev1
## (2026-08-12)


<details>
<summary> Update balena-yocto-scripts to 4b858287c2b8eb6ffb7bedb66908ddde47525605 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.4
> ### (2026-08-12)
> 
> * Deploy the hostApp with `os-profiles` draft release channel [Christina Ying Wang]
> 

</details>

# v7.9.4
## (2026-08-12)


<details>
<summary> Update layers/meta-balena to 5463b02b0ad994f9823194c7be374580ff632958 [balena-renovate[bot]] </summary>

> ## meta-balena-7.9.4
> ### (2026-08-11)
> 
> * hostapp: Add deploy assets to hostapp composition [Kyle Harding]
> 

</details>

# v7.9.3+rev5
## (2026-08-12)


<details>
<summary> Update balena-yocto-scripts to 325619779b25b2bec08c597375a65c016f799cae [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.3
> ### (2026-08-12)
> 
> * Update GitHub Actions [balena-renovate[bot]]
> 

</details>

# v7.9.3+rev4
## (2026-08-12)


<details>
<summary> Update balena-yocto-scripts to 26e9cb3412bf98631343dc2594875b4c96149f5d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.2
> ### (2026-08-12)
> 
> * Add source-mirror-setup dependency to All Jobs [Kyle Harding]
> 

</details>

# v7.9.3+rev3
## (2026-08-11)

* Set branch to master for meta-balena-hab in .gitmodules [Florin Sarbu]

# v7.9.3+rev2
## (2026-08-11)


<details>
<summary> Update balena-yocto-scripts to 41fe121711c72f671c4b756f3e19f89f0d9561cc [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.1
> ### (2026-08-11)
> 
> * Update Pin ubuntu Docker tag to 3b06811 [balena-renovate[bot]]
> 

</details>

# v7.9.3+rev1
## (2026-08-10)


<details>
<summary> Update balena-yocto-scripts to 96d6632cc5a14d6ff10ef0c5b28f0be733708e9d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.42.0
> ### (2026-08-10)
> 
> * yocto-build-deploy: Transport artifacts via lzma-artifact-action [Kyle Harding]
> * hostapp-deploy: Verify required release assets before finalizing [Kyle Harding]
> * hostapp-deploy: Group extension release assets by service [Kyle Harding]
> * hostapp-deploy: Always deploy as draft and finalize after asset upload [Kyle Harding]
> * hostapp-deploy: Run on ubuntu-24.04 instead of self-hosted [Kyle Harding]
> * deploy: Create deflates via python script during deploy [Kyle Harding]
> 

</details>

# v7.9.3
## (2026-08-08)


<details>
<summary> Update layers/meta-balena to c806f4ead5c1fb34ed161266c2ed07a7c3b150d6 [balena-renovate[bot]] </summary>

> ## meta-balena-7.9.3
> ### (2026-08-08)
> 
> * balena-extension-runtime: do not duplicate binary [Alex Gonzalez]
> * balena-extension-runtime: update to v1.2.1 [Alex Gonzalez]
> 

</details>

# v7.9.2+rev3
## (2026-08-08)


<details>
<summary> Update contracts to 410a252de768cef05e71bde5417361819dda50e1 [balena-renovate[bot]] </summary>

> ## contracts-2.0.147
> ### (2026-08-04)
> 
> * Add device family and manufacturer metadata [Pranas Ziaukas]
> 

</details>

# v7.9.2+rev2
## (2026-08-08)

* Update layers/poky to 445a6223929b9a7a62b575093659e3d9e1aba982 [balena-renovate[bot]]

# v7.9.2+rev1
## (2026-08-08)

* Update layers/meta-cyclonedx to 221bf15bf2081d1d025f069429f1b94a14d520af [balena-renovate[bot]]

# v7.9.2
## (2026-08-07)


<details>
<summary> Update layers/meta-balena to 669cd979a6d181271989e268bdb334c600b16955 [balena-renovate[bot]] </summary>

> ## meta-balena-7.9.2
> ### (2026-08-07)
> 
> * extra-udev-rules: Disable power management on mlan* wireless network interfaces [Florin Sarbu]
> 

</details>

# v7.9.1
## (2026-08-07)


<details>
<summary> Update layers/meta-balena to f388c39586de4919dfa25d37eb0a85198932d148 [balena-renovate[bot]] </summary>

> ## meta-balena-7.9.1
> ### (2026-08-07)
> 
> * recipes-containers/balena-extension-runtime: Enable Wrynose builds [Alexandru Costache]
> 

</details>

# v7.9.0
## (2026-08-04)


<details>
<summary> Update layers/meta-balena to baae0ef03631452b132d9a4cf88bf1b191387d67 [balena-renovate[bot]] </summary>

> ## meta-balena-7.9.0
> ### (2026-08-04)
> 
> * docs: update hostapp extensions kernel abi compatibility section [Alex Gonzalez]
> * balena-hostapp-extension: add class [Alex Gonzalez]
> * kernel-override-hooks: add recipe [Alex Gonzalez]
> * os-helpers-extensions: use kernel image hash as kernel-abi-id [Alex Gonzalez]
> * os-helpers-bootenv: leave hup variables to bootloaders hooks [Alex Gonzalez]
> * rollback-health: use standard os logging [Alex Gonzalez]
> * initrdscripts(abroot): kernel selection [Alex Gonzalez]
> * balena-image-bootloader-initramfs: add mount data stage [Alex Gonzalez]
> * initrdscript: add stage2 data partition mount [Alex Gonzalez]
> 
> ## meta-balena-7.8.1
> ### (2026-08-01)
> 
> * initrdscripts: check alignment of data partition in resindataexpander [Michal Toman]
> 

</details>

# v7.8.0+rev1
## (2026-07-31)

* Update layers/meta-balena-hab to 8e9c4cb99a1e17c2cc4217eaf2861e0c13938cbc [balena-renovate[bot]]
* Fix IMAGE_ROOTFS_SIZE override shadowing HAB build [guille-vega]

# v7.8.0
## (2026-07-29)


<details>
<summary> Update layers/meta-balena to 05f71c5607f293a7bc162db6570f40bd5522393f [balena-renovate[bot]] </summary>

> ## meta-balena-7.8.0
> ### (2026-07-29)
> 
> * mobynit: update to v1.1.0 [Alex Gonzalez]
> 

</details>

# v7.7.2+rev1
## (2026-07-25)


<details>
<summary> Update balena-yocto-scripts to 8aa037bbf693fcebce7a7e4e219c6d75d2dead22 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.41.9
> ### (2026-07-24)
> 
> * Update docker/login-action action to v4 [balena-renovate[bot]]
> 

</details>

# v7.7.2
## (2026-07-24)


<details>
<summary> Update layers/meta-balena to f953cbe62e7bd00402a5ad083d8a7431a00ec3c4 [balena-renovate[bot]] </summary>

> ## meta-balena-7.7.2
> ### (2026-07-24)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to dacce76 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.120
>> #### (2026-07-24)
>> 
>> * Update balena-os/leviathan-worker to v2.10.41 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.119
>> #### (2026-07-23)
>> 
>> * Update balena-os/leviathan-worker to v2.10.40 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.118
>> #### (2026-07-23)
>> 
>> * Update balena-io/balena-cli to v25.1.10 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.117
>> #### (2026-07-23)
>> 
>> * core/lib/common/worker.js: improve reliability of segmented image upload [guille-vega]
>> 
>> ### leviathan-2.36.116
>> #### (2026-07-16)
>> 
>> * Update alpine Docker tag to v3.18.12 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.115
>> #### (2026-07-16)
>> 
>> * Update core/contracts digest to a4ab96e [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.114
>> #### (2026-07-14)
>> 
>> * Update Pin dependencies [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v7.7.1+rev4
## (2026-07-23)

* unpin flowzone, track @master [Kyle Harding]
* Update layers/meta-openembedded to ce8539c941f6fcbecaca4d16640ac105c0595589 [balena-renovate[bot]]

# v7.7.1+rev3
## (2026-07-23)

* Set explicit partition size overrides for each machine [guille-vega]

# v7.7.1+rev2
## (2026-07-22)

* packagegroups/packagegroup-balena-connectivity: Install AX210 wifi and bt firmware [Alexandru Costache]
* recipes-kernel/linux-firmware: Install AX210 fw version 66 [Alexandru Costache]

# v7.7.1+rev1
## (2026-07-22)

* Update balena-os/github-workflows to 95c18f8b04886c36223acc04a531c6af10086910 [balena-renovate[bot]]

# v7.7.1
## (2026-07-21)


<details>
<summary> Update layers/meta-balena to 39c491e9d0a69b17cbb27e4305affa4ed8174618 [balena-renovate[bot]] </summary>

> ## meta-balena-7.7.1
> ### (2026-07-21)
> 
> * tests: os: led: check LED_FILE exists on device, and stop counting sdterr [Ryan Cooke]
> 
> ## meta-balena-7.7.0
> ### (2026-07-15)
> 
> * image-types: tag hostapp during import so it includes RepoTags [Alex Gonzalez]
> * hostapp-update-hooks: add extensions support [Alex Gonzalez]
> * packagegroup-resin: add extension OCI runtime [Alex Gonzalez]
> * balena: register extensions runtime [Alex Gonzalez]
> * balena-extension-runtime: add recipe [Alex Gonzalez]
> * os-helpers: add bootenv helper [Alex Gonzalez]
> * os-helpers: add extensions helper [Alex Gonzalez]
> * docker-disk: remove built-in extension support [Alex Gonzalez]
> * hostapp-extensions-update: remove recipe. [Alex Gonzalez]
> 
> ## meta-balena-7.6.0
> ### (2026-07-14)
> 
> * mobynit: update to v1.0.1 [Alex Gonzalez]
> 

</details>

# v7.5.11+rev4
## (2026-07-21)


<details>
<summary> Update contracts to a4ab96e2b9f6f8c40f80072f7dd1d2369eb7466e [balena-renovate[bot]] </summary>

> ## contracts-2.0.146
> ### (2026-07-16)
> 
> * Modify existing device family and manufacturer metadata [Pranas Ziaukas]
> 
> ## contracts-2.0.145
> ### (2026-07-01)
> 
> * hw/device-type: Add Jetson AGX Thor Devkit contract [Alexandru Costache]
> 
> ## contracts-2.0.144
> ### (2026-05-19)
> 
> * hw.device-type/beaglebone-ai64: Add the beaglebone-ai-64 alias to align with its device repo definition [Thodoris Greasidis]
> 

</details>

# v7.5.11+rev3
## (2026-07-21)

* Update layers/poky to 393064579dfdd0ed2d4ed4c27d238d7d2292c08b [balena-renovate[bot]]

# v7.5.11+rev2
## (2026-07-20)


<details>
<summary> Update balena-yocto-scripts to 4c19733cad4cd1473d196d41ea7d2f4531913172 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.41.8
> ### (2026-07-15)
> 
> * Update GitHub Actions [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.41.7
> ### (2026-07-14)
> 
> * Update product-os/review-commit-action action to v0.3.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.41.6
> ### (2026-07-13)
> 
> * Update balena-io/balena-cli to v25 [balena-renovate[bot]]
> 

</details>

# v7.5.11+rev1
## (2026-07-20)

* fix imx-boot configs count check [guille-vega]
* remove unused wireless firmware except intel and qualcomm [guille-vega]
* remove Qualcomm & QCA connectivity FW [guille-vega]
* layers/meta-bsp-imx8mm: Update u-boot-compulab from 3.2 to 4.2.0 [Kirill Kapranov]

# v7.5.11
## (2026-07-16)


<details>
<summary> Update layers/meta-balena to 5bf69c082904fa5f585b96325fb66ed72e401674 [balena-renovate[bot]] </summary>

> ## meta-balena-7.5.11
> ### (2026-07-12)
> 
> 
> <details>
> <summary> Update balena-supervisor to v18 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-18.2.2
>> #### (2026-07-06)
>> 
>> * Clean up supervisor images in the database [Felipe Lalanne]
>> 
>> ### balena-supervisor-18.2.1
>> #### (2026-07-02)
>> 
>> * Clarify documentation on device tags API [Jonathan Berger]
>> 
>> ### balena-supervisor-18.2.0
>> #### (2026-06-22)
>> 
>> * Rename the supervisor service to core on the commposition [Felipe Lalanne]
>> * Report the supervisor main service to backend [Felipe Lalanne]
>> 
>> ### balena-supervisor-18.1.2
>> #### (2026-06-22)
>> 
>> * Docs: clarify behavior for `PATCH /v2/device/tags` [Pagan Gazzard]
>> 
>> ### balena-supervisor-18.1.1
>> #### (2026-06-05)
>> 
>> * Pass correct value for restart policy 'no' [Felipe Lalanne]
>> 
>> ### balena-supervisor-18.1.0
>> #### (2026-06-03)
>> 
>> * Remove any overrides created by helios and restore service [Felipe Lalanne]
>> * Revert "Add `helios` service to composition" [Felipe Lalanne]
>> 
>> ### balena-supervisor-18.0.0
>> #### (2026-05-27)
>> 
>> * Add `helios` service to composition [Felipe Lalanne]
>> * Restrict supervisor API listen address when overriding port [Felipe Lalanne]
>> * Use RESIN_BOARD_REV OS release info as a fallback [Felipe Lalanne]
>> * Add BALENA_HOST_OS_BUILD as environment variable [Felipe Lalanne]
>> * Add firewall configurations for the override port [Felipe Lalanne]
>> * Allow overriding apiEndpoint from a database field [Felipe Lalanne]
>> 
>> ### balena-supervisor-17.8.5
>> #### (2026-05-26)
>> 
>> * Convert extra_hosts separator from `=` to `:` [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.8.4
>> #### (2026-05-21)
>> 
>> * Remove debugging-supervisor docs in favor of moving directly to docs [Matthew Yarmolinsky]
>> 
>> ### balena-supervisor-17.8.3
>> #### (2026-05-20)
>> 
>> * Remove update-locking docs in favor of moving them directly to the docs [Matthew Yarmolinsky]
>> 
> 
> </details>
> 
> 
> ## meta-balena-7.5.10
> ### (2026-07-09)
> 
> * kernel-image-initramfs: multi-kernel support [Alex Gonzalez]
> * kernel-balena-noimage: remove upstream rrecommends [Alex Gonzalez]
> * kernel-balena-override: add config fragment support [Alex Gonzalez]
> * kernel-balena: add multi kernel support [Alex Gonzalez]
> 
> ## meta-balena-7.5.9
> ### (2026-07-08)
> 
> * renovate: Append major/minor/patch updates with change-type footer [Kyle Harding]
> 
> ## meta-balena-7.5.8
> ### (2026-07-07)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to a8266fb [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.113
>> #### (2026-07-06)
>> 
>> * Update balena-os/leviathan-worker to v2.10.35 [Florin Sarbu]
>> * core/lib/common/worker.js: Switch to segmented OS image upload to worker [Florin Sarbu]
>> 
> 
> </details>
> 
> 
> ## meta-balena-7.5.7
> ### (2026-06-24)
> 
> * classes/image-balena: Cleanup issue file in Wrynose [Alexandru Costache]
> 
> ## meta-balena-7.5.6
> ### (2026-06-23)
> 
> * tests: Add uptime regression test to the os suite [Kyle Harding]
> * coreutils: Restore /proc/uptime read so uptime works on scarthgap [Kyle Harding]
> 
> ## meta-balena-7.5.5
> ### (2026-06-22)
> 
> * meta-balena-esr: Use GitHub REST API for verified commits [Kyle Harding]
> 
> ## meta-balena-7.5.4
> ### (2026-06-21)
> 
> * balena: bump balena-engine to restore 1777 default for bare tmpfs mounts [Kyle Harding]
> 
> ## meta-balena-7.5.3
> ### (2026-06-19)
> 
> * networkmanager_%.bbappend: Don't remove /usr/lib/NetworkManager/conf.d from the rootfs [Florin Sarbu]
> 
> ## meta-balena-7.5.2
> ### (2026-06-17)
> 
> * recipes-core/systemd: Fix building with Wrynose [Alexandru]
> 
> ## meta-balena-7.5.1
> ### (2026-06-15)
> 
> * tests: Define imx8mmebcrs16a1 as flasherConfig type [Florin Sarbu]
> 

</details>


<details>
<summary> Update balena-yocto-scripts to 7d1760c79d5584f3d6bf9a1c2d0e796b6a5b5d82 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.41.5
> ### (2026-06-29)
> 
> * yocto-build-deploy: replace pattern based all history first parent match [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.41.4
> ### (2026-06-23)
> 
> * Decode base64-encoded GitHub App private key before token generation [Kyle Harding]
> * Update actions/create-github-app-token action to v3 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.41.3
> ### (2026-06-10)
> 
> * Update GitHub Actions [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.41.2
> ### (2026-06-04)
> 
> * yocto-build-deploy: soft-skip schema validation when not in checkout [Kyle Harding]
> * yocto-build-deploy: normalize composition placeholders to __VAR__ form [Kyle Harding]
> 
> ## balena-yocto-scripts-1.41.1
> ### (2026-06-03)
> 
> * Update aws/aws-cli to v2.34.61 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.41.0
> ### (2026-06-03)
> 
> * Add hostapp composition build pipeline [Kyle Harding]
> 
> ## balena-yocto-scripts-1.40.0
> ### (2026-06-02)
> 
> * Make release asset upload step required [Kyle Harding]
> 
> ## balena-yocto-scripts-1.39.35
> ### (2026-05-16)
> 
> * build/barys: Add Wrynose build support [Alexandru Costache]
> 
> ## balena-yocto-scripts-1.39.34
> ### (2026-05-07)
> 
> * Dockerfile_yocto-build-env: Switch to docker-ce, pin 28.5.2 [Kyle Harding]
> 

</details>

* Reduce kernel & balena-bootloader size [guille-vega]

# v7.5.0
## (2026-06-15)


<details>
<summary> Update layers/meta-balena to 41e0a2b58347b68c322346cbfe3513e7858dce6f [balena-renovate[bot]] </summary>

> ## meta-balena-7.5.0
> ### (2026-06-12)
> 
> * conf/layer.conf: Specify Wrynose compatibility [Alexandru Costache]
> 
> ## meta-balena-7.4.1
> ### (2026-06-11)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to a310841 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.112
>> #### (2026-06-10)
>> 
>> * core/lib: Make Protected Management Frames (PMF) support optional / disabled when creating the wifi connection profile [Florin Sarbu]
>> 
> 
> </details>
> 
> 
> ## meta-balena-7.4.0
> ### (2026-06-09)
> 
> * systemd: add configuration to ignore lid switch events [Dr Bill Mcilhargey]
> 
> ## meta-balena-7.3.0
> ### (2026-06-09)
> 
> * tests: pieeprom test raspberrypi4 and CM4 [Yann CARDAILLAC]
> 
> ## meta-balena-7.2.1
> ### (2026-06-05)
> 
> * hostapp.yml: Add root hostapp composition for all boards [Kyle Harding]
> 
> ## meta-balena-7.2.0
> ### (2026-05-29)
> 
> * balena: Remove aufs as a supported storage driver [Kyle Harding]
> * balena: Remove aufs-to-overlay2 storage migration drop-in [Kyle Harding]
> * go: Upgrade to 1.24.6 from upstream walnascar recipes [Kyle Harding]
> * balena: Update balena engine to v25.0.14 [Kyle Harding]
> 
> ## meta-balena-7.1.1
> ### (2026-05-28)
> 
> * Remove some docs in favor of moving them directly to the product docs [Matthew Yarmolinsky]
> 
> ## meta-balena-7.1.0
> ### (2026-05-27)
> 
> * remove all bins from nss to save some place [Yann CARDAILLAC]
> 
> ## meta-balena-7.0.7
> ### (2026-05-26)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 053da9e [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.111
>> #### (2026-05-21)
>> 
>> * Update balena-io/balena-cli to v25 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.110
>> #### (2026-05-20)
>> 
>> * e2e: probe supervisor /ping instead of /v1/healthy [Kyle Harding]
>> 
>> ### leviathan-2.36.109
>> #### (2026-04-27)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.108
>> #### (2026-04-22)
>> 
>> * Update core/contracts digest to 7c3bf64 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.107
>> #### (2026-04-20)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-7.0.6
> ### (2026-05-25)
> 
> * wpa_supplicant: enable OWE networks [Michal Toman]
> 
> ## meta-balena-7.0.5
> ### (2026-05-21)
> 
> * image-balena: include size of boot directory in HUP check [Alex Gonzalez]
> 
> ## meta-balena-7.0.4
> ### (2026-05-20)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.8.2 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.8.2
>> #### (2026-05-19)
>> 
>> * Pin back to Node 22 / Alpine 3.22 [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.8.1
>> #### (2026-05-13)
>> 
>> * Update systeminformation to v5.31.6 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.8.0
>> #### (2026-05-01)
>> 
>> * Add a `PATCH /v2/device/tags` endpoint to tell the supervisor device tags to report [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.7.5
>> #### (Invalid date)
>> 
>> * Trim whitespaces around dtparam input values [Christina Ying Wang]
>> * Fix dtparam parsing for comma-separated values [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.7.4
>> #### (2026-04-29)
>> 
>> * Fix the network connectivity check [Felipe Lalanne]
>> 
>> ### balena-supervisor-17.7.3
>> #### (2026-04-20)
>> 
>> * Fix error propagation is fsUtils.touch [Pagan Gazzard]
>> * Convert code to async/await [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.7.2
>> #### (2026-04-14)
>> 
>> * Firewall: avoid `exports.` to improve type-checking [Pagan Gazzard]
>> 
> 
> </details>
> 
> 
> ## meta-balena-7.0.3
> ### (2026-05-13)
> 
> * plymouth: start after udev settle [Michal Toman]
> 
> ## meta-balena-7.0.2
> ### (2026-05-11)
> 
> * kernel-balena: address CVE-2026-43284 [Alex Gonzalez]
> 
> ## meta-balena-7.0.1
> ### (2026-05-08)
> 
> * kernel-balena: address CVE-2026-31431 [Alex Gonzalez]
> 

</details>

# v7.0.0+rev4
## (2026-05-02)

* Update product-os/flowzone to 7e10a76d99df42af630a4fcade4bde64f36a151d [balena-renovate[bot]]

# v7.0.0+rev3
## (2026-05-02)

* Update product-os/flowzone to 4b69bf10c6a124979d7c283321f65dd96a6ae09b [balena-renovate[bot]]

# v7.0.0+rev2
## (2026-05-02)

* Update product-os/flowzone to 2c10fb0127b291130c919849bb6ae04daa8dfec1 [balena-renovate[bot]]

# v7.0.0+rev1
## (2026-05-01)


<details>
<summary> Update balena-yocto-scripts to 23eb6005eba2a46be19a28a8e94d382257966b52 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.33
> ### (2026-05-01)
> 
> * yocto-build-deploy.yml: Wait for self-CI helper image before Build [Kyle Harding]
> * yocto-build-deploy.yml: Override helper image tag for self-CI [Kyle Harding]
> * Dockerfile_yocto-build-env: Pin docker.io to 27.x [Kyle Harding]
> 
> ## balena-yocto-scripts-1.39.32
> ### (Invalid date)
> 
> * Set the default source-mirror environment to balena-production.us-east-1 [Kyle Harding]
> * Backup shared-downloads to S3 on build failure [Kyle Harding]
> * .github/workflows/yocto-build-deploy.yml: Add the rust crates to MIRRORS [Florin Sarbu]
> 

</details>

# v7.0.0
## (2026-04-29)


<details>
<summary> Update layers/meta-balena to 40263171117a11d10fcf1469214588e65a77b8d0 [balena-renovate[bot]] </summary>

> ## meta-balena-7.0.0
> ### (2026-04-24)
> 
> * mobynit: update to v1.0.0 [Alex Gonzalez]
> 

</details>

# v6.12.11+rev4
## (2026-04-29)

* Update balena-os/github-workflows to 6fdae9ec102bb2deaa0bd767155687fafd538436 [balena-renovate[bot]]

# v6.12.11+rev3
## (2026-04-29)

* Update layers/meta-freescale to bb581c2ab90f37c5f3204f24c79d878f1a7a0976 [balena-renovate[bot]]

# v6.12.11+rev2
## (2026-04-23)


<details>
<summary> Update contracts to 7c3bf64c92a839dcbf02cfd69367392e7728fcde [balena-renovate[bot]] </summary>

> ## contracts-2.0.143
> ### (2026-04-22)
> 
> * hw.device-type: Add new device-type Compulab IOT-LINK Gateway [Florin Sarbu]
> 
> ## contracts-2.0.142
> ### (2026-04-09)
> 
> * Update iot-gate-imx8plus-d1d8 to remove Wifi and BT [Alexandru Costache]
> 

</details>

# v6.12.11+rev1
## (2026-04-23)

* Update product-os/flowzone to 3b69c8f20fbd2f43b5fcedb31373d7c45e86948e [balena-renovate[bot]]

# v6.12.11
## (2026-04-23)


<details>
<summary> Update layers/meta-balena to cc6d368d0efde0552b2cab398ea005848cc51d6c [balena-renovate[bot]] </summary>

> ## meta-balena-6.12.11
> ### (2026-04-23)
> 
> * tests: cloud: Stop waiting for healthy supervisor in cloud suite before preload test [Ryan Cooke]
> 
> ## meta-balena-6.12.10
> ### (2026-04-21)
> 
> * balena-bootloader.bbclass: Add required CONFIG_NLS_ISO8859_1 as built-in [Florin Sarbu]
> 
> ## meta-balena-6.12.9
> ### (2026-04-16)
> 
> * Fix modemmanager build on dunfell [Florin Sarbu]
> 
> ## meta-balena-6.12.8
> ### (2026-04-13)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 2e945b4 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.106
>> #### (2026-04-13)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.105
>> #### (2026-04-11)
>> 
>> * Update actions/upload-artifact digest to 043fb46 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.104
>> #### (2026-04-10)
>> 
>> * Update balena-os/leviathan-worker to v2.10.30 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.103
>> #### (2026-04-10)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.102
>> #### (2026-04-10)
>> 
>> * core/contracts: Update submodule to v2.0.142 [Alexandru Costache]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.12.7
> ### (2026-04-11)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.7.1 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.7.1
>> #### (2026-04-08)
>> 
>> * Fix bug in single -> multicontainer migration of legacy app.json [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.7.0
>> #### (2026-04-07)
>> 
>> * Return updateStatus in /v2/applications/state [Felipe Lalanne]
>> * Ensure all downloading images are reported [Felipe Lalanne]
>> 
>> ### balena-supervisor-17.6.32
>> #### (2026-04-07)
>> 
>> * Convert many lodash usages to native equivalents [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.31
>> #### (2026-04-07)
>> 
>> * Tests: remove unused file [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.30
>> #### (2026-04-06)
>> 
>> * Update to typescript 6.x / es2025 [Pagan Gazzard]
>> * Remove nodejs 20/22 from the test matrix as we only ship with/truly support 24.x [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.29
>> #### (2026-04-03)
>> 
>> * Update lodash to v4.18.1 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.6.28
>> #### (2026-04-03)
>> 
>> * config/backends: Allow setting custom dtb on iot-gate-imx8plus [Alexandru Costache]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.12.6
> ### (2026-04-10)
> 
> * Update actions/checkout digest to de0fac2 [balena-renovate[bot]]
> 
> ## meta-balena-6.12.5
> ### (2026-04-09)
> 
> * .github/workflows: Remove discontinued machines [Florin Sarbu]
> 
> ## meta-balena-6.12.4
> ### (2026-04-02)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.6.27 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.6.27
>> #### (2026-04-01)
>> 
>> * Webpack: target the built js files directly [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.26
>> #### (2026-04-01)
>> 
>> * Fix connectivity healthcheck [Felipe Lalanne]
>> 
>> ### balena-supervisor-17.6.25
>> #### (Invalid date)
>> 
>> * Remove unused `stateReportErrors` variable [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.24
>> #### (Invalid date)
>> 
>> * Switch from pinejs-client-request to pinejs-client-fetch [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.23
>> #### (Invalid date)
>> 
>> * Fix inconsistent handling of `null` vs `undefined` for `getEntryPoint` [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.22
>> #### (2026-03-28)
>> 
>> * Fix pify promisified method names [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.6.21
>> #### (2026-03-27)
>> 
>> * Migratinng legacy databases: fix handling no compatible releases [Pagan Gazzard]
>> * Update to using balena-api v7 [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.20
>> #### (2026-03-26)
>> 
>> * Use `pify` for promisifying request [Pagan Gazzard]
>> * Use `Promise` as the return type for async request methods [Pagan Gazzard]
>> * Replace `Bluebird.filter` with async/await equivalent [Pagan Gazzard]
>> * Remove bluebird from migration files by converting to async/await [Pagan Gazzard]
>> * Replace `Bluebird.timeout` with `p-timeout` [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.19
>> #### (2026-03-26)
>> 
>> * Avoid unnecessary `Promise`s in `ConfigBackend.matches` implementations [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.18
>> #### (2026-03-26)
>> 
>> * Switch locks to using native resource management functionality [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.17
>> #### (2026-03-26)
>> 
>> * Convert `forEach` to `for` loops where appropriate [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.16
>> #### (2026-03-24)
>> 
>> * mdns-lookup: improve typings [Pagan Gazzard]
>> * mdns-lookup: remove setting explicit `verbatim: true` as it already defaults true [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.15
>> #### (2026-03-24)
>> 
>> * Update migration.ts [giuseppe443]
>> 
>> ### balena-supervisor-17.6.14
>> #### (2026-03-20)
>> 
>> * Build: avoid needing to `mv` all files immediately after compiling [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.13
>> #### (2026-03-20)
>> 
>> * Tests: switch from `require` to `fs` for loading JSON fixtures [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.12
>> #### (2026-03-18)
>> 
>> * Remove legacy tests as they are not being run and no longer work [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.11
>> #### (2026-03-18)
>> 
>> * Update to nodejs 24.x, alpine 3.23 [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.10
>> #### (2026-03-17)
>> 
>> 
>> <details>
>> <summary> Update dependencies [Pagan Gazzard] </summary>
>> 
>>> #### balena-register-device-9.0.16
>>> ##### (2026-02-22)
>>> 
>>> * Update dependency balena-config-karma to v4.0.3 [balena-renovate[bot]]
>>> 
>>> #### balena-register-device-9.0.15
>>> ##### (2026-02-19)
>>> 
>>> * Add id-token: write permission for NPM OIDC publishing [Kyle Harding]
>>> 
>>> #### balena-register-device-9.0.14
>>> ##### (2025-11-24)
>>> 
>>> * Remove stub `@types/uuid` dependency [Pagan Gazzard]
>>> 
>>> #### balena-register-device-9.0.13
>>> ##### (2025-11-13)
>>> 
>>> * Update dependency uuid to v13 [balena-renovate[bot]]
>>> 
>>> #### balena-register-device-9.0.12
>>> ##### (2025-11-11)
>>> 
>>> * Update dependency mocha to v11 [balena-renovate[bot]]
>>> 
>>> #### balena-register-device-9.0.11
>>> ##### (2025-11-11)
>>> 
>>> * Update dependency @types/mocha to v10 [balena-renovate[bot]]
>>> 
>>> #### balena-register-device-9.0.10
>>> ##### (2025-11-11)
>>> 
>>> * Update dependency @balena/lint to v9 [balena-renovate[bot]]
>>> 
>>> #### balena-register-device-9.0.9
>>> ##### (2025-11-11)
>>> 
>>> * Update dependency buffer to v6 [balena-renovate[bot]]
>>> 
>>> #### balena-register-device-9.0.8
>>> ##### (2025-11-11)
>>> 
>>> * Update uuid to v11 [balena-renovate[bot]]
>>> 
>>> #### balena-register-device-9.0.7
>>> ##### (2025-04-10)
>>> 
>>> * Tests: remove use of chai-as-promised [Pagan Gazzard]
>>> 
>>> #### balena-register-device-9.0.6
>>> ##### (2025-04-10)
>>> 
>>> * Update dependency karma to v6 [SECURITY] [balena-renovate[bot]]
>>> 
>>> #### balena-register-device-9.0.5
>>> ##### (2025-03-19)
>>> 
>>> * Update dependency balena-config-karma to v4.0.2 [balena-renovate[bot]]
>>> 
>>> #### node-docker-delta-5.0.1
>>> ##### (2026-02-19)
>>> 
>>> * Add id-token: write permission for NPM OIDC publishing [Kyle Harding]
>>> 
>>> #### node-docker-delta-5.0.0
>>> ##### (2026-02-04)
>>> 
>>> * Remove bluebird dependency [Pagan Gazzard]
>>> 
>>> <details>
>>> <summary> Update docker-toolbelt to 7.x, dropping support for docker < 1.10 (released Feb 2016) [Pagan Gazzard] </summary>
>>> 
>>>> ##### docker-toolbelt-7.0.0
>>>> ###### (2026-02-02)
>>>> 
>>>> * Update @types/dockerode to 4.x [Pagan Gazzard]
>>>> * Switch to ESM [Pagan Gazzard]
>>>> * Update tsconfig target to es2024 [Pagan Gazzard]
>>>> * Update minimum supported nodejs version to ^22.22.0 || >=24.13.0 [Pagan Gazzard]
>>>> * Drop support for docker < 1.10 (released Feb 2016) [Pagan Gazzard]
>>>> 
>>>> ##### docker-toolbelt-6.0.14
>>>> ###### (2025-10-07)
>>>> 
>>>> * Remove `event-stream` in favor of built-in alternatives [Pagan Gazzard]
>>>> 
>>> 
>>> </details>
>>> 
>>> * Switch to ESM [Pagan Gazzard]
>>> * Update tsconfig target to es2024 [Pagan Gazzard]
>>> * Update minimum supported nodejs version to ^22.22.0 || >=24.13.0 [Pagan Gazzard]
>>> 
>>> #### node-docker-delta-4.1.1
>>> ##### (2025-10-07)
>>> 
>>> 
>>> <details>
>>> <summary> Update dependencies [Pagan Gazzard] </summary>
>>> 
>>>> ##### docker-toolbelt-6.0.13
>>>> ###### (2025-10-06)
>>>> 
>>>> * Update actions/checkout digest to 08eba0b [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.12
>>>> ###### (2025-10-06)
>>>> 
>>>> * Update dependencies [Pagan Gazzard]
>>>> 
>>>> ##### docker-toolbelt-6.0.11
>>>> ###### (2025-04-16)
>>>> 
>>>> * Update actions/setup-node digest to 49933ea [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.10
>>>> ###### (2025-04-11)
>>>> 
>>>> * Update dependency typedoc to ^0.28.0 [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.9
>>>> ###### (2025-04-10)
>>>> 
>>>> * Update peaceiris/actions-gh-pages action to v4 [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.8
>>>> ###### (2025-04-10)
>>>> 
>>>> * Update dependency rimraf to v6 [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.7
>>>> ###### (2025-04-10)
>>>> 
>>>> * Update dependency balena-semver to v3 [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.6
>>>> ###### (2025-04-02)
>>>> 
>>>> * Update dependency mocha to v11 [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.5
>>>> ###### (2025-03-25)
>>>> 
>>>> * Update actions/setup-node action to v4 [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.4
>>>> ###### (2025-03-19)
>>>> 
>>>> * Pin dependencies [balena-renovate[bot]]
>>>> 
>>>> ##### docker-toolbelt-6.0.3
>>>> ###### (2024-09-27)
>>>> 
>>>> * CI: Update checkout settings [Pagan Gazzard]
>>>> 
>>> 
>>> </details>
>>> 
>>> 
>>> #### node-systemd-0.5.11
>>> ##### (2026-02-19)
>>> 
>>> * Add id-token: write permission for NPM OIDC publishing [Kyle Harding]
>>> 
>>> #### node-systemd-0.5.10
>>> ##### (2025-04-10)
>>> 
>>> * Update dependency @balena/lint to v8 [balena-renovate[bot]]
>>> 
>>> #### node-systemd-0.5.9
>>> ##### (2025-04-07)
>>> 
>>> * Update Rust crate tokio to v1.38.2 [SECURITY] [balena-renovate[bot]]
>>> 
>>> #### node-systemd-0.5.8
>>> ##### (2025-04-02)
>>> 
>>> * Update dependency mocha to v11 [balena-renovate[bot]]
>>> 
>>> #### node-systemd-0.5.7
>>> ##### (2025-03-19)
>>> 
>>> * Update docker/login-action action to v3.4.0 [balena-renovate[bot]]
>>> 
>>> #### node-systemd-0.5.6
>>> ##### (2025-03-19)
>>> 
>>> * Update actions/upload-artifact action to v4.6.2 [balena-renovate[bot]]
>>> 
>>> #### node-systemd-0.5.5
>>> ##### (2025-03-19)
>>> 
>>> * Update ghcr.io/balena-os/mock-systemd-bus Docker tag to v0.2.3 [balena-renovate[bot]]
>>> 
>>> #### node-systemd-0.5.4
>>> ##### (2025-03-19)
>>> 
>>> * Pin actions/setup-node action to 1a4442c [balena-renovate[bot]]
>>> 
>>> #### node-systemd-0.5.3
>>> ##### (2025-03-19)
>>> 
>>> * Update actions/upload-artifact action to v4.6.1 [balena-renovate[bot]]
>>> 
>>> #### node-systemd-0.5.2
>>> ##### (2025-02-07)
>>> 
>>> * Update to Node 20 [Christina Ying Wang]
>>> 
>>> #### node-systemd-0.5.1
>>> ##### (2024-11-18)
>>> 
>>> * Explicitly set GH_TOKEN permissions [Anton Belodedenko]
>>> 
>>> #### balena-compose-7.4.0
>>> ##### (2026-03-06)
>>> 
>>> * Mark balena-sdk v23 as supported [Pagan Gazzard]
>>> * Mark balena-sdk to the peer dependency it is [Pagan Gazzard]
>>> 
>>> #### balena-compose-7.3.3
>>> ##### (2026-02-24)
>>> 
>>> * Add id-token: write permission for NPM OIDC publishing [Kyle Harding]
>>> 
>>> #### balena-compose-7.3.2
>>> ##### (2026-01-08)
>>> 
>>> * Add ts-node to dev deps [joshbwlng]
>>> * Update dependency ts-mocha to v11 [balena-renovate[bot]]
>>> 
>>> #### balena-compose-7.3.1
>>> ##### (2026-01-06)
>>> 
>>> * Set label values to stringified number [joshbwlng]
>>> 
>>> #### balena-compose-7.3.0
>>> ##### (2025-12-19)
>>> 
>>> * Support sw.os and sw.kernel contract requirement variants, allow multiple variants [Christina Ying Wang]
>>> 
>> 
>> </details>
>> 
>> 
>> ### balena-supervisor-17.6.9
>> #### (2026-03-17)
>> 
>> * Update alpine to 3.22 to get latest nodejs 22.x / npm 11.x [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.8
>> #### (2026-03-16)
>> 
>> * Update @types/dockerode to 3.3.47 [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.7
>> #### (2026-03-16)
>> 
>> * Relax UUID regex in deconstructDockerName [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.6.6
>> #### (2026-03-16)
>> 
>> * Typings: replace `UnwrappedPromise` with typescript built-in `Awaited` [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.5
>> #### (2026-03-16)
>> 
>> * Tests: add nodejs 24 to the automated nodejs test matrix [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.6.4
>> #### (2026-03-11)
>> 
>> * mount-partitions: create data directory [Alex Gonzalez]
>> 
> 
> </details>
> 
> 

</details>

# v6.12.3+rev8
## (2026-04-04)


<details>
<summary> Update balena-yocto-scripts to 1fd57160c9dea8e511e1c7dea52902438c6e45d8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.31
> ### (2026-04-03)
> 
> * Update aws/aws-cli to v2.34.23 [balena-renovate[bot]]
> 

</details>

# v6.12.3+rev7
## (2026-04-04)

* Update product-os/flowzone to 9ba87de4b6abf49c021894388f81de59bfa4a523 [balena-renovate[bot]]

# v6.12.3+rev6
## (2026-04-04)

* Update layers/meta-freescale-3rdparty to 738a0022b709feebf1672cbe574bc987933b806f [balena-renovate[bot]]

# v6.12.3+rev5
## (2026-04-01)


<details>
<summary> Update balena-yocto-scripts to 108f3c8fd68bcc4c09b015cafab1db722fdf71d5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.30
> ### (2026-04-01)
> 
> * Update balena-io/balena-cli to v24 [balena-renovate[bot]]
> 

</details>

# v6.12.3+rev4
## (2026-04-01)

* Update layers/meta-openembedded to 9d8ef26a9693e2c70ae34abe1a753873d42ec588 [balena-renovate[bot]]

# v6.12.3+rev3
## (2026-03-29)


<details>
<summary> Update balena-yocto-scripts to 8774b8f641bd002becca624e213e0dba330205c8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.29
> ### (2026-03-28)
> 
> * stop running AMI delete on failure step if no AMI created, and stop AMI deploy on non-finalised workflow-dispatch [Ryan Cooke]
> * workflows: simplify esr check to tag comparison [Alex Gonzalez]
> 

</details>

# v6.12.3+rev2
## (2026-03-28)

* Update balena-os/github-workflows to [balena-renovate[bot]]

# v6.12.3+rev1
## (2026-03-27)

* Update layers/poky to cf615e1d3bde7e5cb53b56b67954bc6e75bbb1d6 [balena-renovate[bot]]

# v6.12.3
## (2026-03-27)


<details>
<summary> Update layers/meta-balena to f3eea3ba73b68ef4cb633efc6077ac5baced1fe1 [balena-renovate[bot]] </summary>

> ## meta-balena-6.12.3
> ### (2026-03-26)
> 
> * initrdscripts: Unmount the state partition before kexec [Michal Toman]
> 

</details>

# v6.12.2
## (2026-03-21)


<details>
<summary> Update layers/meta-balena to 0cc73f5481ae9ac26369e78806fd7c907a6a4aeb [balena-renovate[bot]] </summary>

> ## meta-balena-6.12.2
> ### (2026-03-20)
> 
> * balena-supervisor: remove redundant bind mounts and DOCKER_ROOT [Alex Gonzalez]
> * balena-supervisor: remove apps.json initialization from start script [Alex Gonzalez]
> * balena-supervisor: remove restart from engine run command [Alex Gonzalez]
> 

</details>

# v6.12.1
## (2026-03-18)


<details>
<summary> Update layers/meta-balena to a41a740681e9ce082f7fe1b5775eb2c3e834b371 [balena-renovate[bot]] </summary>

> ## meta-balena-6.12.1
> ### (2026-03-18)
> 
> * os/tests: Fix sporadic failure in recover-sshd-socket [Alexandru Costache]
> 

</details>

# v6.12.0
## (2026-03-17)


<details>
<summary> Update layers/meta-balena to fac181a337cfca547ebc14dbdccabe055c78b2de [balena-renovate[bot]] </summary>

> ## meta-balena-6.12.0
> ### (2026-03-17)
> 
> * add flock and lockfile documentation [Yann CARDAILLAC]
> 

</details>

# v6.11.14+rev2
## (2026-03-17)

* Update layers/poky to 02c15addea7c3303552df5994ce0616b2059388c [balena-renovate[bot]]

# v6.11.14+rev1
## (2026-03-17)


<details>
<summary> Update contracts to 7225779853a3904517285bd19f7e2be44026c108 [balena-renovate[bot]] </summary>

> ## contracts-2.0.141
> ### (2026-03-16)
> 
> * iot-gate-imx8plus: replace dram size range with explicit dram sizes [Alex Gonzalez]
> 
> ## contracts-2.0.140
> ### (2026-03-11)
> 
> * iot-gate-imx8plus-d1d8: Enable bluetooth and wifi [Florin Sarbu]
> 
> ## contracts-2.0.139
> ### (2026-03-11)
> 
> * ucm-imx93: Set wifi and bt to false [Florin Sarbu]
> 
> ## contracts-2.0.138
> ### (2026-03-09)
> 
> * contracts/raspberrypi5: Update device name to mention CM5 support [Alexandru]
> 

</details>

# v6.11.14
## (2026-03-17)


<details>
<summary> Update layers/meta-balena to bb0a239a4af553121713ddbb527cf445105c197d [balena-renovate[bot]] </summary>

> ## meta-balena-6.11.14
> ### (2026-03-16)
> 
> * wpa-supplicant: Align to recipe from Scarthgap [Florin Sarbu]
> 
> ## meta-balena-6.11.13
> ### (2026-03-14)
> 
> * tcgtool: update to v0.1.4 [Michal Toman]
> 

</details>

# v6.11.12+rev2
## (2026-03-17)

* Update layers/meta-freescale to f1ecdeec20dd95d2eab6c6d9036b2a2309b7d862 [balena-renovate[bot]]

# v6.11.12+rev1
## (2026-03-15)

* Update layers/meta-openembedded to 8a598a2bc9199a4fbb9008a32ab143fb509a0933 [balena-renovate[bot]]

# v6.11.12
## (2026-03-14)


<details>
<summary> Update layers/meta-balena to 735a3d3bf89ea21b8d6c303fcdeadac60599cf6e [balena-renovate[bot]] </summary>

> ## meta-balena-6.11.12
> ### (2026-03-14)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 6430fad [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.101
>> #### (2026-03-11)
>> 
>> * Update core/contracts digest to ab2042b [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.100
>> #### (2026-03-09)
>> 
>> * Update core/contracts digest to 73054ac [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.99
>> #### (2026-03-09)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.98
>> #### (2026-03-07)
>> 
>> * Update docker/setup-buildx-action action to v4 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.97
>> #### (2026-03-02)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.11.11
> ### (2026-03-10)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.6.3 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.6.3
>> #### (2026-03-10)
>> 
>> * Only report download progress if service status is `Downloading` [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.11.10
> ### (2026-03-05)
> 
> * efitools: update to master [Michal Toman]
> 
> ## meta-balena-6.11.9
> ### (2026-03-04)
> 
> * recipes-support/hostapp-update-hooks: Deploy blacklisted bootloader files [Alexandru Costache]
> 
> ## meta-balena-6.11.8
> ### (2026-03-03)
> 
> * hostapp-update-hooks: allow GRUB downgrade during secure boot rollbacks [Michal Toman]
> 
> ## meta-balena-6.11.7
> ### (2026-03-02)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.6.2 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.6.2
>> #### (2026-02-25)
>> 
>> * Fix storage usage over-reporting caused by duplicate mount points [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.6.1
>> #### (2026-02-19)
>> 
>> * Update systeminformation to v5.30.8 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.6.0
>> #### (2026-02-17)
>> 
>> * Rewrite lock mechanism doc to include flock as well [Yann CARDAILLAC]
>> 
>> ### balena-supervisor-17.5.3
>> #### (2026-02-15)
>> 
>> * Update webpack to v5.104.1 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.5.2
>> #### (2026-02-10)
>> 
>> * Preserve unmanaged fields in extra_uEnv.txt [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.5.1
>> #### (2026-02-10)
>> 
>> * Do not rely on container timestamps to check for dependency start [felipe]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.11.6
> ### (2026-02-28)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4ac50e6 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.96
>> #### (2026-02-28)
>> 
>> * Update balena-os/leviathan-worker to v2.10.29 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.95
>> #### (2026-02-28)
>> 
>> * Update actions/upload-artifact action to v7 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.94
>> #### (2026-02-25)
>> 
>> * Update balena-os/leviathan-worker to v2.10.27 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.93
>> #### (2026-02-23)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.92
>> #### (2026-02-16)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.91
>> #### (2026-02-09)
>> 
>> * Update balena-os/leviathan-worker to v2.10.26 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.90
>> #### (2026-02-09)
>> 
>> * Update balena-os/leviathan-worker to v2.10.25 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.89
>> #### (2026-02-09)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.88
>> #### (2026-02-07)
>> 
>> * Update actions/checkout digest to de0fac2 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.87
>> #### (2026-02-02)
>> 
>> * Update balena-os/leviathan-worker to v2.10.24 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.86
>> #### (2026-02-02)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.85
>> #### (2026-01-27)
>> 
>> * Update balena-os/leviathan-worker to v2.10.23 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.84
>> #### (2026-01-26)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.83
>> #### (2026-01-20)
>> 
>> * Update balena-os/leviathan-worker to v2.10.22 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.82
>> #### (2026-01-19)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.81
>> #### (2026-01-12)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.80
>> #### (2026-01-05)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.11.5
> ### (2026-02-25)
> 
> * kernel-balena.bbclass: Enable support for traditional iptables backends for newer kernels [Florin Sarbu]
> 
> ## meta-balena-6.11.4
> ### (2026-02-23)
> 
> * tests/modem: Skip modem test on unsupported Orin device-type [Alexandru]
> 

</details>

# v6.11.3+rev1
## (2026-03-13)

* workflows: workflows: Move testing to BC from BM [Ryan Cooke]

# v6.11.3
## (2026-02-20)


<details>
<summary> Update layers/meta-balena to da0ec5aac21ee02dab8be843a37dee512ff37ffe [balena-renovate[bot]] </summary>

> ## meta-balena-6.11.3
> ### (2026-02-20)
> 
> * balena-bootloader.bbclass: disable more unnecessary drivers [Michal Toman]
> * balena-bootloader.bbclass: add spaces to BALENA_CONFIGS appends [Michal Toman]
> 

</details>

# v6.11.2
## (2026-02-19)


<details>
<summary> Update layers/meta-balena to dcb45126741d9f454c1e98d4cf47cd37b46e2a2d [balena-renovate[bot]] </summary>

> ## meta-balena-6.11.2
> ### (2026-02-18)
> 
> * tests:modem: Disable for kontron-come-xelx [Florin Sarbu]
> 

</details>

# v6.11.1+rev1
## (2026-02-19)


<details>
<summary> Update balena-yocto-scripts to 2649a8d9024a2986d092dff178da9bd14c39f189 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.28
> ### (2026-02-18)
> 
> * Update aws/aws-cli to v2.33.25 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.27
> ### (2026-02-13)
> 
> * Remove dead AMI script and its Dockerfile dependencies [Kyle Harding]
> * Replace deprecated `balena key add` with `balena ssh-key add` [Kyle Harding]
> 

</details>

# v6.11.1
## (2026-02-17)


<details>
<summary> Update layers/meta-balena to f37c4fd776dfcec74405e137fe79e24a7a92a924 [balena-renovate[bot]] </summary>

> ## meta-balena-6.11.1
> ### (2026-02-17)
> 
> * peak: Update to version 9.0 [Florin Sarbu]
> 
> ## meta-balena-6.11.0
> ### (2026-02-11)
> 
> * openssh: Add sshd.socket burst protection recovery timer [Kyle Harding]
> 

</details>

# v6.10.26+rev1
## (2026-02-13)

* Update layers/poky to 58f9b898daef8272184b1be176a18428f9f9d9b3 [balena-renovate[bot]]

# v6.10.26
## (2026-02-11)


<details>
<summary> Update layers/meta-balena to 4e641880ccacff9e6bd93183affa53ca7767f5f3 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.26
> ### (2026-02-10)
> 
> * kernel-devsrc.bb: Use recipe from OpenEmbedded Core layer for 6.18+ kernels [Florin Sarbu]
> 

</details>

# v6.10.25+rev2
## (2026-02-10)


<details>
<summary> Update balena-yocto-scripts to ce65d6b439fc7e34c2b8bdf179694f8291bd3012 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.26
> ### (2026-02-10)
> 
> * Update aws/aws-cli to v2.33.18 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.25
> ### (2026-02-07)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.96 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.24
> ### (2026-02-07)
> 
> * Update aws-actions/configure-aws-credentials action to v6 [balena-renovate[bot]]
> 

</details>

# v6.10.25+rev1
## (2026-02-07)


<details>
<summary> Update balena-yocto-scripts to d24e4721220e297b44aa4ce3678a9d1324d0e58d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.23
> ### (2026-02-06)
> 
> * Update aws/aws-cli to v2.33.17 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.22
> ### (2026-02-04)
> 
> * Update aws/aws-cli to v2.33.14 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.21
> ### (2026-02-01)
> 
> * Update docker/login-action action to v3.7.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.20
> ### (2026-02-01)
> 
> * Update aws/aws-cli to v2.33.12 [balena-renovate[bot]]
> 

</details>

# v6.10.25
## (2026-02-04)


<details>
<summary> Update layers/meta-balena to 98fc1f506f9a2d33106eb4e60073f2dab057e196 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.25
> ### (2026-02-03)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.5.0 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.5.0
>> #### (2026-02-03)
>> 
>> * Make withExclusive always cancel pending and running calls [Christina Ying Wang]
>> * Remove usingInferStepsLock [Christina Ying Wang]
>> * Don't generate redundant kill steps for services already stopping [Christina Ying Wang]
>> * Don't retry fetch if aborted [Christina Ying Wang]
>> * Bump docker-progress to 5.4.1 [Christina Ying Wang]
>> * Replace applyIntermediateTarget with ExclusiveRunner [Christina Ying Wang]
>> * Use ExclusiveRunner for triggerApplyTarget [Christina Ying Wang]
>> * ExclusiveRunner: Add pending call cancellation [Christina Ying Wang]
>> * ExclusiveRunner: Add running call cancellation to trigger() [Christina Ying Wang]
>> * Implement ExclusiveRunner class with mutual exclusion & priority [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.4.6
>> #### (2026-02-03)
>> 
>> * Remove reference links in update-locking.md [Jonathan Berger]
>> 
>> ### balena-supervisor-17.4.5
>> #### (2026-01-22)
>> 
>> * Remove object-capturing closure in triggerFetch abortSignal [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.4.4
>> #### (2026-01-22)
>> 
>> * Update lodash to v4.17.23 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.4.3
>> #### (2026-01-22)
>> 
>> * Update @balena/sbvr-types to v11 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.10.24
> ### (Invalid date)
> 
> * extra firmware test fix bbb kernel module [Yann CARDAILLAC]
> 
> ## meta-balena-6.10.23
> ### (2026-01-29)
> 
> * Revert "packagegroup-resin: Add systemd-analyze to production images as well" [Kyle Harding]
> 
> ## meta-balena-6.10.22
> ### (2026-01-27)
> 
> * tests: Update kernel-module-build submodule [Alexandru Costache]
> 
> ## meta-balena-6.10.21
> ### (2026-01-26)
> 
> * classes/kernel-balena: Fix typo in kernel-balena.bbclass [Alexandru Costache]
> * Fix type allSetConfigs -> allSetKernelConfigs [Christina Ying Wang]
> 
> ## meta-balena-6.10.20
> ### (2026-01-26)
> 
> * Update actions/setup-python digest to a309ff8 [balena-renovate[bot]]
> 

</details>

# v6.10.19+rev2
## (2026-01-27)


<details>
<summary> Update balena-yocto-scripts to d4705f993634d478dac6b2dedcc0dad87b97f43f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.19
> ### (2026-01-27)
> 
> * Update aws/aws-cli to v2.33.7 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.18
> ### (2026-01-24)
> 
> * Update actions/checkout action to v6.0.2 [balena-renovate[bot]]
> 

</details>

# v6.10.19+rev1
## (2026-01-27)

* Update layers/poky to ff118ede826a9ae45eb35025a5f7f612880fba01 [balena-renovate[bot]]

# v6.10.19
## (2026-01-23)


<details>
<summary> Update layers/meta-balena to e512a0e8408220005e47cc1f7eec5411e034efc4 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.19
> ### (2026-01-23)
> 
> * Further reduce the size of the balena bootloader by removing PTP clock support [Florin Sarbu]
> 
> ## meta-balena-6.10.18
> ### (2026-01-21)
> 
> * initrdscripts: export IS_ROLLBACK and ROOT_PART flags from abroot script [Michal Toman]
> * initrdscripts: add extrafw script [Michal Toman]
> * initrdscripts: separate mounting boot partition from abroot [Michal Toman]
> 

</details>

# v6.10.17+rev2
## (2026-01-23)

* Update layers/meta-openembedded to 8f5f5cf4b335a09313c48394c62bfb614868fc1e [balena-renovate[bot]]

# v6.10.17+rev1
## (2026-01-23)


<details>
<summary> Update balena-yocto-scripts to 8dab33579c6e2fbafed0ca57735a6b0c0da40379 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.17
> ### (2026-01-22)
> 
> * Update aws/aws-cli to v2.33.5 [balena-renovate[bot]]
> 

</details>

# v6.10.17
## (2026-01-21)


<details>
<summary> Update layers/meta-balena to 5fdbeb1984d50a9f7c9a5e5404771838c2670d67 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.17
> ### (2026-01-21)
> 
> * Update vacuum-size to 128M to match vacuum.conf and journald-balena-os.conf [Chris Sawer]
> 
> ## meta-balena-6.10.16
> ### (2026-01-20)
> 
> * os-helpers: safe-reboot: always sync filesystem before reboot [Alex Gonzalez]
> 

</details>

# v6.10.15+rev8
## (2026-01-20)


<details>
<summary> Update balena-yocto-scripts to a64a7325c164749c5fcdd46468d29b43f232c733 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.16
> ### (2026-01-20)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.15
> ### (2026-01-17)
> 
> * Update aws/aws-cli to v2.33.2 [balena-renovate[bot]]
> 

</details>

# v6.10.15+rev7
## (2026-01-17)


<details>
<summary> Update balena-yocto-scripts to bccb2c71b193c49e3134680ac8cd2713c751dfb0 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.14
> ### (2026-01-17)
> 
> * Update balena-io/balena-cli to v23.2.30 [balena-renovate[bot]]
> 

</details>

# v6.10.15+rev6
## (2026-01-17)


<details>
<summary> Update balena-yocto-scripts to 238b5924af314b07b34b8d15c7aed134a5438bc4 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.13
> ### (2026-01-17)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.95 [balena-renovate[bot]]
> 

</details>

# v6.10.15+rev5
## (2026-01-14)


<details>
<summary> Update balena-yocto-scripts to 9f18bf21add2a8a3ffa0b96aba7416ba2d752e27 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.12
> ### (2026-01-14)
> 
> * Update aws/aws-cli to v2.32.34 [balena-renovate[bot]]
> 

</details>

# v6.10.15+rev4
## (2026-01-14)


<details>
<summary> Update balena-yocto-scripts to 829fc3c99e238dd8a4f2c4bbfa84fac209e2b351 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.11
> ### (2026-01-14)
> 
> * Update actions/upload-artifact action to v6 [balena-renovate[bot]]
> 

</details>

# v6.10.15+rev3
## (2026-01-14)

* Update layers/meta-openembedded to 7d4507f226bd2af939d4482fb14a809867ece939 [balena-renovate[bot]]

# v6.10.15+rev2
## (2026-01-14)


<details>
<summary> Update balena-yocto-scripts to d3e228e92b3c9f714f4514206f085fa76c2f6629 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.10
> ### (2026-01-13)
> 
> * yocto-build-deploy.yml: Search for build logs only in the location where they are produced [Florin Sarbu]
> 

</details>

# v6.10.15+rev1
## (2026-01-12)


<details>
<summary> Update balena-yocto-scripts to bf41c3ab59edafcb639f490752f7008d8a2d3c0d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.9
> ### (2026-01-03)
> 
> * Update actions/download-artifact action to v7 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.39.8
> ### (2026-01-02)
> 
> * Update balena-io/balena-cli to v23.2.14 [balena-renovate[bot]]
> 

</details>

# v6.10.15
## (2026-01-12)


<details>
<summary> Update layers/meta-balena to 45031eb688e478a90151d1d48e79ad86c0b27b19 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.15
> ### (2026-01-12)
> 
> * os-helpers/os-helpers-bootloader-config: Add support for whitelisted cmdline args [Alexandru Costache]
> 
> ## meta-balena-6.10.14
> ### (2026-01-09)
> 
> * initrdscripts: Unlock mutex if regenerate_uuid fails in fsuuidsinit [Michal Toman]
> 
> ## meta-balena-6.10.13
> ### (2026-01-08)
> 
> * tests/extra-firmware: Skip post-reboot extra-firmware check for a specific device [Alexandru Costache]
> 
> ## meta-balena-6.10.12
> ### (2026-01-08)
> 
> * Reduce the size of the balena bootloader by removing unused functionality [Florin Sarbu]
> 
> ## meta-balena-6.10.11
> ### (2026-01-07)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.4.2 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.4.2
>> #### (2026-01-06)
>> 
>> * Parse multiple child contracts listed under an `or` clause [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.10.10
> ### (2026-01-06)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.4.1 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.4.1
>> #### (2026-01-05)
>> 
>> * backends: Enable configurable power modes and fan profiles for all Jetson Orin devices [Alexandru Costache]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.10.9
> ### (2026-01-04)
> 
> * kernel-balena.bbclass: Enable DMA-BUF memory heaps [Michal Toman]
> 
> ## meta-balena-6.10.8
> ### (2026-01-01)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c2b518d [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.79
>> #### (2025-12-29)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.78
>> #### (2025-12-22)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.10.7
> ### (Invalid date)
> 
> * add extra firmware tests [Yann CARDAILLAC]
> * recipes-support/os-extra-firmware: Extract extra-firmware volume data path [Alexandru Costache]
> 

</details>

# v6.10.6+rev4
## (2026-01-09)

* adapt to meta-balena-hab additions [Alex Gonzalez]

# v6.10.6+rev3
## (2025-12-31)


<details>
<summary> Update balena-yocto-scripts to d8ce8169949e64dbf2bf58aa9f10ac4b7103076d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.7
> ### (Invalid date)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.10.6+rev2
## (2025-12-30)


<details>
<summary> Update balena-yocto-scripts to 6ed7f28e2ad3c545946bfcebfc29b25e3359d63a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.6
> ### (Invalid date)
> 
> * Fix condition to check for test suites in workflow [Kyle Harding]
> 
> ## balena-yocto-scripts-1.39.5
> ### (2025-12-29)
> 
> * Update aws/aws-cli to v2.32.25 [balena-renovate[bot]]
> 

</details>

# v6.10.6+rev1
## (2025-12-29)


<details>
<summary> Update balena-yocto-scripts to 2e406edb7c4176625542b371fb1007c7ffe2d266 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.4
> ### (2025-12-29)
> 
> * Update GitHub Actions [balena-renovate[bot]]
> 

</details>

# v6.10.6
## (2025-12-24)


<details>
<summary> Update layers/meta-balena to 8cd6c8ecaae04beabee77873db6407b8eda4d805 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.6
> ### (2025-12-24)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.4.0 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.4.0
>> #### (2025-12-19)
>> 
>> * Support sw.kernel version and slug requirements for container contracts [Christina Ying Wang]
>> * Support sw.os version and slug requirements for container contracts [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.3.6
>> #### (2025-12-18)
>> 
>> * Update systeminformation to v5.27.14 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.3.5
>> #### (2025-12-18)
>> 
>> * patch: only apply noop for download-then-kill strategy and fix integration tests [Rob Thein]
>> * patch: Fix premature locking for metadata-only changes [Rob Thein]
>> 
>> ### balena-supervisor-17.3.4
>> #### (2025-12-18)
>> 
>> * Update tsconfig.module to node20 and TS to 5.9.x [felipe]
>> 
>> ### balena-supervisor-17.3.3
>> #### (2025-12-16)
>> 
>> * Log errors and warnings to stderr [felipe]
>> * Revert moduleResolution to node16 [felipe]
>> 
>> ### balena-supervisor-17.3.2
>> #### (2025-12-16)
>> 
>> * Update tsconfig targets for node22 [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.3.1
>> #### (2025-12-15)
>> 
>> * Remove unused direct dependency on pinejs-client-core [Pagan Gazzard]
>> 
>> ### balena-supervisor-17.3.0
>> #### (2025-12-15)
>> 
>> * Purge extra-firmware system volume with purge action [Christina Ying Wang]
>> * Configure services to use extra-firmware volume if feature label present [Christina Ying Wang]
>> * Create extra firmware volume on startup and write volume to config.json [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.2.5
>> #### (2025-12-15)
>> 
>> * Update lint-staged to v16 [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.2.4
>> #### (2025-12-15)
>> 
>> * Update @types/sinon to v21 [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.2.3
>> #### (2025-12-15)
>> 
>> * Update @balena/compose to v7 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.10.5
## (2025-12-23)


<details>
<summary> Update layers/meta-balena to 3c4875e4136989285a784656bfc6614dd379a913 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.5
> ### (2025-12-23)
> 
> * classes/kernel-balena: Enable support for xz firmware compression [Alexandru]
> 

</details>

# v6.10.4+rev1
## (2025-12-20)


<details>
<summary> Update balena-yocto-scripts to ea6132dc7a5e420392215ce41d19b1617f793af8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.3
> ### (2025-12-19)
> 
> * Update aws/aws-cli to v2.32.21 [balena-renovate[bot]]
> 

</details>

# v6.10.4
## (2025-12-20)


<details>
<summary> Update layers/meta-balena to a5bae83f8032f24e17f47af3673f7eda96561f0c [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.4
> ### (2025-12-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c80702b [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.77
>> #### (2025-12-20)
>> 
>> * Update docker/setup-buildx-action digest to 8d2750c [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.76
>> #### (2025-12-19)
>> 
>> * Update balena-os/leviathan-worker to v2.10.20 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.75
>> #### (2025-12-19)
>> 
>> * Core: worker: enable configurable flashing timeout [Ryan Cooke]
>> 
>> ### leviathan-2.36.74
>> #### (2025-12-16)
>> 
>> * Update balena-os/leviathan-worker to v2.10.18 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.73
>> #### (2025-12-15)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.72
>> #### (2025-12-13)
>> 
>> * Update actions/upload-artifact action to v6 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.10.3+rev1
## (2025-12-19)


<details>
<summary> Update balena-yocto-scripts to d8c7bbeedc15361a8921527539142eb4604457fe [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.2
> ### (2025-12-17)
> 
> * Update aws/aws-cli to v2.32.18 [balena-renovate[bot]]
> 

</details>

# v6.10.3
## (2025-12-15)


<details>
<summary> Update layers/meta-balena to 560b3c5c44d1c99dfb8fdd2cb790d28e366374f1 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.3
> ### (2025-12-15)
> 
> * remove disk watchdog logs [Yann CARDAILLAC]
> 

</details>

# v6.10.2+rev1
## (2025-12-13)

* Update layers/poky to 2c05660b21c7cc1082aeac8b75d8a2d82e249f63 [balena-renovate[bot]]

# v6.10.2
## (2025-12-13)


<details>
<summary> Update layers/meta-balena to f90bf403b93602fddf32f0cb4081f9b58864cf34 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.2
> ### (2025-12-13)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.2.2 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.2.2
>> #### (2025-12-11)
>> 
>> * Improve issue of very early container logs potentially being dropped [Pagan Gazzard]
>> 
> 
> </details>
> 
> 

</details>

# v6.10.1+rev1
## (2025-12-12)


<details>
<summary> Update balena-yocto-scripts to 8cbefeedbc99bb8a29a28e9540dee75e216b172f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.1
> ### (2025-12-11)
> 
> * Update aws/aws-cli to v2.32.15 [balena-renovate[bot]]
> 

</details>

# v6.10.1
## (2025-12-12)


<details>
<summary> Update layers/meta-balena to f8542a3b92f2c76f7051477d298422f7cdd5238b [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.1
> ### (2025-12-11)
> 
> * balena-os.inc: Enable firmware compression by default [Michal Toman]
> 

</details>

# v6.10.0
## (2025-12-11)


<details>
<summary> Update layers/meta-balena to df3211d5c6f07b9732f5d9a69087bccc0b55d022 [balena-renovate[bot]] </summary>

> ## meta-balena-6.10.0
> ### (2025-12-11)
> 
> * networkmanager: update to 1.52.0 [Michal Toman]
> 
> ## meta-balena-6.9.6
> ### (2025-12-11)
> 
> * renovate.json: Remove custom balena-git package rules [Kyle Harding]
> 

</details>

# v6.9.5
## (2025-12-11)


<details>
<summary> Update layers/meta-balena to 2d0309124aa7e782a40477ce4db90a443775ce83 [balena-renovate[bot]] </summary>

> ## meta-balena-6.9.5
> ### (2025-12-10)
> 
> * fix initramfs rootfs script wrong indent [Yann CARDAILLAC]
> 

</details>

# v6.9.4+rev1
## (2025-12-10)

* Update layers/meta-openembedded to 97d4be2839754dadfc326c21948472c2fc2985ce [balena-renovate[bot]]

# v6.9.4
## (2025-12-10)


<details>
<summary> Update layers/meta-balena to 2e6f430bd9727edef17e6a268e461bca3a2bdb0e [balena-renovate[bot]] </summary>

> ## meta-balena-6.9.4
> ### (2025-12-10)
> 
> * Update actions/checkout action to v6 [balena-renovate[bot]]
> 

</details>

# v6.9.3+rev1
## (2025-12-09)

* Update layers/meta-balena-hab to cf1811d6e3b9a74acf1229d222a0a19303b65b26 [balena-renovate[bot]]

# v6.9.3
## (2025-12-09)


<details>
<summary> Update layers/meta-balena to 9ccfacb101b2537a5ea9ebb66fa87ce1aa570e3b [balena-renovate[bot]] </summary>

> ## meta-balena-6.9.3
> ### (2025-12-09)
> 
> * Update actions/setup-python digest to 83679a8 [balena-renovate[bot]]
> 

</details>

# v6.9.2
## (2025-12-08)


<details>
<summary> Update layers/meta-balena to 6bfa26bd140e368e06d72af56cbfc8133f9f0b33 [balena-renovate[bot]] </summary>

> ## meta-balena-6.9.2
> ### (2025-12-08)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 0545105 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.71
>> #### (2025-12-08)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.70
>> #### (2025-12-06)
>> 
>> * Update actions/checkout digest to 8e8c483 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.69
>> #### (2025-12-01)
>> 
>> * Update balena-os/leviathan-worker to v2.10.17 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.68
>> #### (2025-12-01)
>> 
>> * Update balena-os/leviathan-worker to v2.10.16 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.67
>> #### (2025-12-01)
>> 
>> * Update balena-os/leviathan-worker to v2.10.15 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.66
>> #### (2025-12-01)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.65
>> #### (2025-11-22)
>> 
>> * Update actions/checkout action to v6 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.64
>> #### (2025-11-14)
>> 
>> * Update balena-io/balena-cli to v22.5.5 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.63
>> #### (2025-11-11)
>> 
>> * Update balena-io/balena-cli to v22.4.17 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.9.1
> ### (2025-12-08)
> 
> * peak: Update to version 8.20.0 [Florin Sarbu]
> 

</details>

# v6.9.0
## (2025-12-07)


<details>
<summary> Update layers/meta-balena to e0d5ffd55a6dbfee857cdd4455bc37c3f70e7681 [balena-renovate[bot]] </summary>

> ## meta-balena-6.9.0
> ### (2025-12-07)
> 
> * Update ModemManager to 1.24.2 [Florin Sarbu]
> 

</details>

# v6.8.7+rev1
## (2025-12-06)

* Update layers/poky to 40701465df90b38b9068bcbd0ce6aa6587807433 [balena-renovate[bot]]

# v6.8.7
## (2025-12-04)


<details>
<summary> Update layers/meta-balena to 0f9c042a0961c07361fd516ccc93886b6234870c [balena-renovate[bot]] </summary>

> ## meta-balena-6.8.7
> ### (2025-12-04)
> 
> * linux-firmware: Revert packaging i915 firmware by SoC generations [Florin Sarbu]
> 

</details>

# v6.8.6
## (2025-12-04)


<details>
<summary> Update layers/meta-balena to 8584c665b2e32c06d5c2f2f7575576735cda8a56 [balena-renovate[bot]] </summary>

> ## meta-balena-6.8.6
> ### (2025-12-04)
> 
> * tests: os: secureboot: skip bootloader integrity for imx8mp-var-dart-pl1000pp [Alex Gonzalez]
> 

</details>

# v6.8.5
## (2025-12-04)


<details>
<summary> Update layers/meta-balena to 67f46c9f74b3f9a5ffec8ea155071a11f6dd3acf [balena-renovate[bot]] </summary>

> ## meta-balena-6.8.5
> ### (2025-12-03)
> 
> * recipes-support/os-extra-firmware: Add service for configuring extra fw search path [Alexandru Costache]
> 

</details>

# v6.8.4+rev1
## (2025-12-03)


<details>
<summary> Update balena-yocto-scripts to 2c9a51d7ad90ba4625e859aefd503dff0ff6b678 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.39.0
> ### (2025-12-03)
> 
> * verify that keys from SIGN_KMOD_KEY_APPEND ends up properly in kernel [Yann CARDAILLAC]
> 

</details>

# v6.8.4
## (2025-12-03)


<details>
<summary> Update layers/meta-balena to fe80fe27ae9c207378a35f566c40fc8423129a30 [balena-renovate[bot]] </summary>

> ## meta-balena-6.8.4
> ### (2025-12-03)
> 
> * linux-firmware_20240909.bb: Fix packaging amdgpu and various other firmware [Florin Sarbu]
> 
> ## meta-balena-6.8.3
> ### (2025-12-02)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.2.1 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.2.1
>> #### (2025-11-19)
>> 
>> * Fix state engine tests failing with newer version of docker [felipe]
>> * Await provisioning on error before continuing [felipe]
>> 
>> ### balena-supervisor-17.2.0
>> #### (2025-11-03)
>> 
>> * Support io.balena.features.host-os.board-rev feature label [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.1.10
>> #### (Invalid date)
>> 
>> * Stream logs from host os-update.service [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.1.9
>> #### (2025-10-18)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.136 [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.1.8
>> #### (2025-10-17)
>> 
>> * Do not block calls to dbus reboot/shutdown [Felipe Lalanne]
>> 
>> ### balena-supervisor-17.1.7
>> #### (2025-10-16)
>> 
>> * Update deep-object-diff to v1.1.9 [balena-renovate[bot]]
>> 
>> ### balena-supervisor-17.1.6
>> #### (2025-10-16)
>> 
>> * Add back python3 distutils with py3-setuptools [Christina Ying Wang]
>> * Bump dependencies [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.1.5
>> #### (2025-10-16)
>> 
>> * fix(2433): Fix redaction of secrets in env variables logging [Tomas Mella]
>> 
>> ### balena-supervisor-17.1.4
>> #### (2025-10-15)
>> 
>> * Only publish + finalize arm64 & amd64 for staging [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.1.3
>> #### (2025-09-29)
>> 
>> * Clarify that a process should hold a lockfile [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.8.2
> ### (2025-12-02)
> 
> * usb-modeswitch-data: Fix packaging for merged usr [Florin Sarbu]
> 

</details>

# v6.8.1+rev4
## (2025-12-03)


<details>
<summary> Update balena-yocto-scripts to 47c09dfe0998e580adaefd83713a6e38466d0455 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.99
> ### (2025-12-03)
> 
> * Update aws/aws-cli to v2.32.8 [balena-renovate[bot]]
> 

</details>

# v6.8.1+rev3
## (2025-12-03)


<details>
<summary> Update balena-yocto-scripts to faac8aa73d42ccb9b14c3c86ecc7419776cd83ce [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.98
> ### (2025-12-02)
> 
> * Update balena-io/balena-cli to v23.2.2 [balena-renovate[bot]]
> 

</details>

# v6.8.1+rev2
## (2025-12-02)

* Update layers/poky to c76f44b1da3563b8acd364ea0c632265aa3f7e83 [balena-renovate[bot]]

# v6.8.1+rev1
## (2025-11-29)


<details>
<summary> Update balena-yocto-scripts to e13978ea64fc17c594bcdf8f6d894b3864fb1c6b [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.97
> ### (2025-11-29)
> 
> * Update GitHub Actions [balena-renovate[bot]]
> * Update aws/aws-cli to v2.32.4 [balena-renovate[bot]]
> 

</details>

# v6.8.1
## (2025-11-27)


<details>
<summary> Update layers/meta-balena to 74f3bfc67734a173fc733a53c0117bc3e46ee361 [balena-renovate[bot]] </summary>

> ## meta-balena-6.8.1
> ### (2025-11-27)
> 
> * Upgrade linux-firmware from 20230404 to 20240909 [Florin Sarbu]
> 

</details>

# v6.8.0+rev3
## (2025-11-26)


<details>
<summary> Update balena-yocto-scripts to 2b1cf90fb0333b1d8cdb2c3dbf041fd109e563a2 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.96
> ### (2025-11-24)
> 
> * workflows: Add Generic x86_64 (GPT) and Generic AARCH64 device tests [Kyle Harding]
> * Dockerfile_yocto-build-env: Avoid balena CLI duplicate install [Kyle Harding]
> 
> ## balena-yocto-scripts-1.38.95
> ### (2025-11-22)
> 
> * Update actions/create-github-app-token action to v2.2.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.94
> ### (2025-11-22)
> 
> * Update actions/checkout action to v6 [balena-renovate[bot]]
> * Update balena-io/balena-cli to v23.2.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.93
> ### (2025-11-22)
> 
> * Update aws/aws-cli to v2.32.3 [balena-renovate[bot]]
> 

</details>

# v6.8.0+rev2
## (2025-11-25)

* Update layers/poky to 36165cce685e0048fb7a576c009e12d718c80ea1 [balena-renovate[bot]]

# v6.8.0+rev1
## (2025-11-22)

* Update layers/meta-balena-hab to 3018999c0d3443b6f7201ea2b0c5b8320044207c [balena-renovate[bot]]

# v6.8.0
## (2025-11-21)


<details>
<summary> Update layers/meta-balena to 37b7e9efbdbcab4bc487993f5736ec4fe6974f1c [balena-renovate[bot]] </summary>

> ## meta-balena-6.8.0
> ### (2025-11-21)
> 
> * balena: disable buildkit and dependencies with no_buildkit tag [Kyle Harding]
> * balena: Rebase patches onto upstream Moby v20.10.27 [Kyle Harding]
> * go: Update to 1.22.12 for compatibility with balena v20.10.27 [Kyle Harding]
> 

</details>

# v6.7.8+rev1
## (2025-11-21)

* Update layers/poky to 851a3f0c556f18fcbe82717b5acc366cf4b3f676 [balena-renovate[bot]]

# v6.7.8
## (2025-11-21)


<details>
<summary> Update layers/meta-balena to 16de5fd0be3b8c6617df3f3322436356e7fbe8ac [balena-renovate[bot]] </summary>

> ## meta-balena-6.7.8
> ### (2025-11-21)
> 
> * os-helpers: generalize get_sector_size [Alex Gonzalez]
> * tests: secureboot: generalize U-boot binary naming [Alex Gonzalez]
> 

</details>

# v6.7.7+rev2
## (2025-11-21)


<details>
<summary> Update balena-yocto-scripts to 4f6c5853110697283bfc935cae28ca50f3998e79 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.92
> ### (2025-11-20)
> 
> * Update aws/aws-cli to v2.32.2 [balena-renovate[bot]]
> 

</details>

# v6.7.7+rev1
## (2025-11-20)


<details>
<summary> Update balena-yocto-scripts to dfa25a6c2cf888c6edcf47ecd28ff3ac74a313d2 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.91
> ### (2025-11-19)
> 
> * Update aws/aws-cli to v2.31.39 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.90
> ### (2025-11-19)
> 
> * Update balena-io/balena-cli to v23.1.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.89
> ### (2025-11-18)
> 
> * Update balena-io/balena-cli to v23.1.1 [balena-renovate[bot]]
> 

</details>

# v6.7.7
## (2025-11-19)


<details>
<summary> Update layers/meta-balena to 3655901b8a00af49ac09037f45f17227628eefc5 [balena-renovate[bot]] </summary>

> ## meta-balena-6.7.7
> ### (2025-11-18)
> 
> * simplify disk watchdog tests [Yann CARDAILLAC]
> 

</details>

# v6.7.6+rev5
## (2025-11-18)


<details>
<summary> Update balena-yocto-scripts to 67b90ae49c2a0b5384617deae749f452e689323e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.88
> ### (2025-11-18)
> 
> * Update balena-io/balena-cli to v23.0.1 [balena-renovate[bot]]
> 

</details>

# v6.7.6+rev4
## (2025-11-18)


<details>
<summary> Update balena-yocto-scripts to c2ecdef3af72f719f6dd3aec53ccc593cea1b4d9 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.87
> ### (2025-11-18)
> 
> * Update aws/aws-cli to v2.31.38 [balena-renovate[bot]]
> 

</details>

# v6.7.6+rev3
## (2025-11-18)


<details>
<summary> Update balena-yocto-scripts to d9661c193f44684107d6026d1b3ba97459ae3af0 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.86
> ### (2025-11-17)
> 
> * Update balena-io/balena-cli to v23 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.85
> ### (2025-11-15)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.60 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.84
> ### (2025-11-14)
> 
> * Update aws/aws-cli to v2.31.37 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.83
> ### (2025-11-14)
> 
> * Update balena-io/balena-cli to v22.5.5 [balena-renovate[bot]]
> 

</details>

# v6.7.6+rev2
## (2025-11-14)


<details>
<summary> Update balena-yocto-scripts to bec86b37a9c9a1cc5de67bd5ef076b2c82f4db89 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.82
> ### (2025-11-14)
> 
> * Update aws/aws-cli to v2.31.36 [balena-renovate[bot]]
> 

</details>

# v6.7.6+rev1
## (2025-11-14)

* Update layers/meta-openembedded to 07ac1890c843b374c27e150f1a2e53ad3db2a8e4 [balena-renovate[bot]]

# v6.7.6
## (2025-11-14)


<details>
<summary> Update layers/meta-balena to ffa081034b9066c287cb23020c03354bed643ac9 [balena-renovate[bot]] </summary>

> ## meta-balena-6.7.6
> ### (2025-11-13)
> 
> * Update actions/setup-python action to v6 [balena-renovate[bot]]
> 

</details>

# v6.7.5+rev4
## (2025-11-14)


<details>
<summary> Update balena-yocto-scripts to 3340f57f091c22cd00aafe15c2d4fa17661afe2c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.81
> ### (2025-11-13)
> 
> * Update balena-io/balena-cli to v22.5.3 [balena-renovate[bot]]
> 

</details>

# v6.7.5+rev3
## (2025-11-13)


<details>
<summary> Update balena-yocto-scripts to 888ffe70e5bbca3386b502c075de3b25ea8c226c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.80
> ### (2025-11-13)
> 
> * balena-build: Fix typo [Atanas Bunchev]
> 

</details>

# v6.7.5+rev2
## (2025-11-13)


<details>
<summary> Update balena-yocto-scripts to a4c7a6331ad341e58d0f526764107c706513cd30 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.79
> ### (2025-11-13)
> 
> * Update balena-io/balena-cli to v22.5.0 [balena-renovate[bot]]
> 

</details>

# v6.7.5+rev1
## (2025-11-13)


<details>
<summary> Update balena-yocto-scripts to 8e8aa1b8652199dd7947437a7e20ca46d0bc825c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.78
> ### (2025-11-13)
> 
> * Update aws/aws-cli to v2.31.35 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.77
> ### (2025-11-12)
> 
> * Update balena-io/balena-cli to v22.4.17 [balena-renovate[bot]]
> 

</details>

# v6.7.5
## (2025-11-13)


<details>
<summary> Update layers/meta-balena to 79d40cae6a10b5c7e5b3788b541bbfd2eb979648 [balena-renovate[bot]] </summary>

> ## meta-balena-6.7.5
> ### (2025-11-12)
> 
> * kernel-balena.bbclass: Enable required CONFIG_CGROUP_BPF [Florin Sarbu]
> 

</details>

# v6.7.4+rev2
## (2025-11-12)


<details>
<summary> Update balena-yocto-scripts to 052ceda565407997d0e1f8b4addee1ca657ccd4a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.76
> ### (2025-11-11)
> 
> * Update aws/aws-cli to v2.31.34 [balena-renovate[bot]]
> 

</details>

# v6.7.4+rev1
## (2025-11-08)


<details>
<summary> Update balena-yocto-scripts to 946384c0e56c4a900f46a7743352d742182fd543 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.75
> ### (2025-11-07)
> 
> * Update aws/aws-cli to v2.31.32 [balena-renovate[bot]]
> 

</details>

# v6.7.4
## (2025-11-08)


<details>
<summary> Update layers/meta-balena to 79cd1386d3b8319708a10c46153d0af3087fcf80 [balena-renovate[bot]] </summary>

> ## meta-balena-6.7.4
> ### (2025-11-08)
> 
> * add CONFIG_DM_FLAKEY for disk-watchdog testing [Yann CARDAILLAC]
> 
> ## meta-balena-6.7.3
> ### (2025-11-07)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c549c54 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.62
>> #### (2025-11-06)
>> 
>> * Update balena-os/leviathan-worker to v2.10.14 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.7.2
> ### (2025-11-07)
> 
> * balena-os.inc: Enforce PACKAGE_CLASSES to package_ipk [Florin Sarbu]
> 
> ## meta-balena-6.7.1
> ### (2025-11-06)
> 
> * packagegroups/packagegroup-resin-flasher: Set PACKAGE_ARCH [Alexandru Costache]
> * tests/suites: Use USB relay to toggle boot switch on certain devices [Alexandru Costache]
> 
> ## meta-balena-6.7.0
> ### (2025-11-05)
> 
> * add disk-watchdog daemon [Yann CARDAILLAC]
> 
> ## meta-balena-6.6.17
> ### (2025-11-03)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 2a3a310 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.61
>> #### (2025-11-03)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.60
>> #### (2025-11-01)
>> 
>> * Update balena-os/leviathan-worker to v2.10.12 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.59
>> #### (Invalid date)
>> 
>> * Update balena-io/balena-cli to v22.4.16 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.58
>> #### (2025-10-27)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.57
>> #### (2025-10-25)
>> 
>> * Update balena-os/leviathan-worker to v2.10.11 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.56
>> #### (2025-10-25)
>> 
>> * Update actions/upload-artifact action to v5 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.55
>> #### (2025-10-21)
>> 
>> * Update balena-io/balena-cli to v22.4.15 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.6.16
> ### (2025-10-29)
> 
> * recipes-support/balena-config-vars: Avoid failure caused by race in cache file creation [Alexandru Costache]
> 
> ## meta-balena-6.6.15
> ### (2025-10-28)
> 
> * Remove non-autokit DTs from build list [Ryan Cooke]
> 
> ## meta-balena-6.6.14
> ### (2025-10-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 19c382d [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.54
>> #### (2025-10-20)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.53
>> #### (2025-10-17)
>> 
>> * Update balena-io/balena-cli to v22.4.14 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.52
>> #### (2025-10-14)
>> 
>> * Update balena-io/balena-cli to v22.4.13 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.6.13
> ### (2025-10-16)
> 
> * kernel-balena.bbclass: Fix zram failure when setting algorithm [Alexandru]
> 
> ## meta-balena-6.6.12
> ### (2025-10-14)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 8a590d2 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.51
>> #### (2025-10-13)
>> 
>> * Update balena-io/balena-cli to v22.4.12 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.50
>> #### (2025-10-13)
>> 
>> * Update balena-os/leviathan-worker to v2.10.10 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.49
>> #### (2025-10-13)
>> 
>> * Update balena-io/balena-cli to v22.4.11 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.48
>> #### (2025-10-13)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.6.11+rev9
## (2025-11-07)

* Update layers/poky to e2d947b1cce43f3c4ab5cd6bbe69ea466339666b [balena-renovate[bot]]

# v6.6.11+rev8
## (2025-11-07)

* Allow custom meta-balena ref on workflow dispatch [Florin Sarbu]

# v6.6.11+rev7
## (2025-11-07)


<details>
<summary> Update balena-yocto-scripts to 59b2fdf6877cab30725bf57e04c307648a1bcb20 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.74
> ### (2025-11-06)
> 
> * Update aws/aws-cli to v2.31.31 [balena-renovate[bot]]
> 

</details>

# v6.6.11+rev6
## (2025-11-05)

* Update layers/meta-compulab-bsp to 023b36a063197ec4f81fbc770bbb9374ce6218b3 [balena-renovate[bot]]

# v6.6.11+rev5
## (2025-11-05)


<details>
<summary> Update balena-yocto-scripts to 399199715d579cdb47cfcb7f0cc50d7515704907 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.73
> ### (2025-11-04)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.53 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.72
> ### (2025-11-03)
> 
> * Update aws/aws-cli to v2.31.28 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.71
> ### (2025-11-01)
> 
> * Update Pin actions/download-artifact action to 018cc2c [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.70
> ### (2025-11-01)
> 
> * Update aws/aws-cli to v2.31.27 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.69
> ### (2025-11-01)
> 
> * Switch back to official actions/download-artifact action @ v6.0.0 [Kyle Harding]
> 
> ## balena-yocto-scripts-1.38.68
> ### (Invalid date)
> 
> * Update aws/aws-cli to v2.31.26 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.67
> ### (Invalid date)
> 
> * Update balena-io/balena-cli to v22.4.16 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.66
> ### (2025-10-29)
> 
> * Update aws/aws-cli to v2.31.25 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.65
> ### (2025-10-29)
> 
> * Update aws/aws-cli to v2.31.24 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.64
> ### (2025-10-29)
> 
> * Use the target deploy env to preload the supervisor [Kyle Harding]
> 
> ## balena-yocto-scripts-1.38.63
> ### (2025-10-25)
> 
> * Update aws/aws-cli to v2.31.22 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.62
> ### (2025-10-25)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.52 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.61
> ### (2025-10-25)
> 
> * Update actions/upload-artifact action to v5 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.60
> ### (2025-10-23)
> 
> * Update aws/aws-cli to v2.31.21 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.59
> ### (2025-10-23)
> 
> * Update aws/aws-cli to v2.31.20 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.58
> ### (2025-10-23)
> 
> * Update balena-io/balena-cli to v22.4.15 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.57
> ### (2025-10-23)
> 
> * Check test_matrix is non-null before transforming as JSON [Kyle Harding]
> 
> ## balena-yocto-scripts-1.38.56
> ### (2025-10-21)
> 
> * Update aws/aws-cli to v2.31.19 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.55
> ### (2025-10-21)
> 
> * Update aws/aws-cli to v2.31.18 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.54
> ### (2025-10-20)
> 
> * Update acceptable states for previous test runs [Kyle Harding]
> * Fix AMI decrypt step paths [Kyle Harding]
> 
> ## balena-yocto-scripts-1.38.53
> ### (2025-10-18)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.51 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.52
> ### (2025-10-17)
> 
> * Update balena-io/balena-cli to v22.4.14 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.51
> ### (2025-10-16)
> 
> * Update aws/aws-cli to v2.31.17 [balena-renovate[bot]]
> 

</details>

# v6.6.11+rev4
## (2025-10-16)


<details>
<summary> Update balena-yocto-scripts to a1cf9a86cb25f4801013cbda24322757bdcda84b [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.50
> ### (2025-10-15)
> 
> * Update aws/aws-cli to v2.31.16 [balena-renovate[bot]]
> 

</details>

# v6.6.11+rev3
## (2025-10-15)


<details>
<summary> Update balena-yocto-scripts to 5d22b82c0aca49a642d3ae8a9ab1f26a938cd60b [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.49
> ### (2025-10-15)
> 
> * Update balena-io/balena-cli to v22.4.13 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.48
> ### (2025-10-14)
> 
> * Update aws/aws-cli to v2.31.15 [balena-renovate[bot]]
> 

</details>

# v6.6.11+rev2
## (2025-10-14)


<details>
<summary> Update balena-yocto-scripts to fa7ef10ddba1892ffc0ab49e14169c2d5725f229 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.47
> ### (2025-10-13)
> 
> * Update aws/aws-cli to v2.31.14 [balena-renovate[bot]]
> 

</details>

# v6.6.11+rev1
## (2025-10-11)


<details>
<summary> Update balena-yocto-scripts to 4984392b01b955e6ff75a616941f36e0fc5fb511 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.46
> ### (2025-10-11)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.48 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.45
> ### (2025-10-11)
> 
> * Update aws/aws-cli to v2.31.13 [balena-renovate[bot]]
> 

</details>

# v6.6.11
## (2025-10-11)


<details>
<summary> Update layers/meta-balena to bdaec684224e30cdfdb7b8eb434d5a8d975c9c29 [balena-renovate[bot]] </summary>

> ## meta-balena-6.6.11
> ### (2025-10-10)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 9cb148e [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.47
>> #### (2025-10-09)
>> 
>> * Update balena-io/balena-cli to v22.4.10 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.46
>> #### (2025-10-06)
>> 
>> * Update balena-os/leviathan-worker to v2.10.9 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.45
>> #### (2025-10-06)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.6.10+rev10
## (2025-10-11)


<details>
<summary> Update balena-yocto-scripts to 5025a39fadf2c4f71561512b0b0d9b415958f389 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.44
> ### (2025-10-10)
> 
> * Update balena-io/balena-cli to v22.4.11 [balena-renovate[bot]]
> 

</details>

# v6.6.10+rev9
## (2025-10-09)


<details>
<summary> Update balena-yocto-scripts to 17636b4b32662e606d1670f94b4e869e026499d2 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.43
> ### (2025-10-09)
> 
> * Update balena-io/balena-cli to v22.4.10 [balena-renovate[bot]]
> 

</details>

# v6.6.10+rev8
## (2025-10-09)


<details>
<summary> Update balena-yocto-scripts to 42a3124eae2ff7cb313e48163fa5f9dafbf74348 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.42
> ### (2025-10-08)
> 
> * Update aws/aws-cli to v2.31.11 [balena-renovate[bot]]
> 

</details>

# v6.6.10+rev7
## (2025-10-08)


<details>
<summary> Update balena-yocto-scripts to 558629f7ee193dfa3a920376f095410df9241a0c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.41
> ### (2025-10-08)
> 
> * Update GitHub Actions [balena-renovate[bot]]
> 

</details>

# v6.6.10+rev6
## (2025-10-08)


<details>
<summary> Update balena-yocto-scripts to 48aa3346df05d6c758c666d2102f82b3c6ed80cb [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.40
> ### (2025-10-08)
> 
> * Update balena-io/balena-cli to v22.4.9 [balena-renovate[bot]]
> 

</details>

# v6.6.10+rev5
## (2025-10-08)


<details>
<summary> Update balena-yocto-scripts to 16f03f3c8e852f820826503f93202b398df1edbf [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.39
> ### (2025-10-08)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.46 [balena-renovate[bot]]
> 

</details>

# v6.6.10+rev4
## (2025-10-08)


<details>
<summary> Update balena-yocto-scripts to e1caaedcd8961846e35aa557e5c3db86f066a545 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.38
> ### (2025-10-07)
> 
> * Update aws/aws-cli to v2.31.10 [balena-renovate[bot]]
> 

</details>

# v6.6.10+rev3
## (2025-10-07)


<details>
<summary> Update balena-yocto-scripts to 9664fd5cd9042a86b28054958f906210c4e951ea [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.37
> ### (2025-10-07)
> 
> * Update aws/aws-cli to v2.30.7 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.36
> ### (2025-10-07)
> 
> * Fix check for present test matrix when checking test results [Ryan Cooke]
> 

</details>

# v6.6.10+rev2
## (2025-10-07)

* Update layers/meta-openembedded to 96fbc156364fd78530d2bfbe1b8a77789f52997d [balena-renovate[bot]]

# v6.6.10+rev1
## (2025-10-04)

* Update layers/poky to 7f12221f49c32ba320ee175a3f47eb8005db574c [balena-renovate[bot]]

# v6.6.10
## (2025-10-03)


<details>
<summary> Update layers/meta-balena to 3a3fa5f6be255506a45d7a98328e0b5f32e4cac4 [balena-renovate[bot]] </summary>

> ## meta-balena-6.6.10
> ### (2025-10-03)
> 
> * meta-balena-common: Consistently prepend spaces when using append [Alexandru Costache]
> 
> ## meta-balena-6.6.9
> ### (2025-09-29)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.1.2 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.1.2
>> #### (2025-07-28)
>> 
>> * config/backends/power-fan: Enable configurable power and fan for Forecr DSBOARD ORNX Nano 8GB [Alexandru Costache]
>> 
>> ### balena-supervisor-17.1.1
>> #### (2025-06-09)
>> 
>> * Remove memory healthcheck [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.1.0
>> #### (2025-05-28)
>> 
>> * Support target state apply cancellation [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.0.5
>> #### (2025-05-27)
>> 
>> * Exclude reclaimable slab memory from used memory metric [Ken Bannister]
>> 
>> ### balena-supervisor-17.0.4
>> #### (2025-05-22)
>> 
>> * Remove unsupported fields from contract requirements [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.6.8
> ### (2025-09-29)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 73d4851 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.44
>> #### (2025-09-29)
>> 
>> * Update balena-os/leviathan-worker to v2.10.8 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.43
>> #### (2025-09-29)
>> 
>> * Update balena-io/balena-cli to v22.4.9 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.42
>> #### (2025-09-29)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.41
>> #### (2025-09-23)
>> 
>> * Update balena-io/balena-cli to v22.4.8 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.40
>> #### (2025-09-23)
>> 
>> * Update balena-os/leviathan-worker to v2.10.7 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.39
>> #### (2025-09-22)
>> 
>> * Update balena-io/balena-cli to v22.4.7 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.38
>> #### (2025-09-22)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.6.7+rev3
## (2025-09-28)

* Update layers/meta-compulab to a1385858b5f4f109a6ae856562262e9c90eabeba [balena-renovate[bot]]

# v6.6.7+rev2
## (2025-09-25)

* Update layers/poky to 51dc9c464de0703bfbc6f1ee71ac9bea20933a45 [balena-renovate[bot]]

# v6.6.7+rev1
## (2025-09-25)


<details>
<summary> Update balena-yocto-scripts to 4802bd82ff77b1ed887563e676e8ed32f6f2304d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.35
> ### (2025-09-25)
> 
> * Update balena-io/balena-cli to v22.4.8 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.34
> ### (2025-09-22)
> 
> * Update balena-io/balena-cli to v22.4.7 [balena-renovate[bot]]
> 

</details>

# v6.6.7
## (2025-09-19)


<details>
<summary> Update layers/meta-balena to 6af9a3b1261477fc00fb319116ddf76c5606f298 [balena-renovate[bot]] </summary>

> ## meta-balena-6.6.7
> ### (2025-09-19)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to d9e2486 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.37
>> #### (2025-09-18)
>> 
>> * Update balena-io/balena-cli to v22.4.6 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.36
>> #### (2025-09-17)
>> 
>> * Update balena-io/balena-cli to v22.4.5 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.6.6+rev4
## (2025-09-18)


<details>
<summary> Update balena-yocto-scripts to 02be3b22435fe6eea86ee6b4ed8d837d980d732b [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.33
> ### (2025-09-18)
> 
> * Update balena-io/balena-cli to v22.4.6 [balena-renovate[bot]]
> 

</details>

# v6.6.6+rev3
## (2025-09-18)


<details>
<summary> Update balena-yocto-scripts to d2a6803232654447186f61b0ddc8466369df06c2 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.32
> ### (2025-09-18)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.42 [balena-renovate[bot]]
> 

</details>

# v6.6.6+rev2
## (2025-09-17)


<details>
<summary> Update balena-yocto-scripts to 59b3f3e5df5480fc2f26b93482af390f3f7dee8c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.31
> ### (2025-09-17)
> 
> * Update balena-io/balena-cli to v22.4.5 [balena-renovate[bot]]
> 

</details>

# v6.6.6+rev1
## (2025-09-17)

* Update layers/meta-freescale to 7286bef07802fc493894c5917a315d53c8fe2191 [balena-renovate[bot]]

# v6.6.6
## (2025-09-17)


<details>
<summary> Update layers/meta-balena to df95d0ce9fe722cde7c478e8c9e4b33fdda0999c [balena-renovate[bot]] </summary>

> ## meta-balena-6.6.6
> ### (2025-09-17)
> 
> * Condition the start of update-balena-supervisor.service after internet connectivity [Florin Sarbu]
> 

</details>

# v6.6.5+rev3
## (2025-09-17)

* Update layers/meta-openembedded to 5c138125018fef4b240e62b664a809d19f4b26a5 [balena-renovate[bot]]

# v6.6.5+rev2
## (2025-09-17)


<details>
<summary> Update balena-yocto-scripts to 7084f3fe4ba0a5f088379cbc269d13b80babe873 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.30
> ### (2025-09-16)
> 
> * Update aws/aws-cli to v2.30.3 [balena-renovate[bot]]
> 

</details>

# v6.6.5+rev1
## (2025-09-16)


<details>
<summary> Update balena-yocto-scripts to 1cc4ee6817c0bc1ebac5eacad0e05f0bed28bb99 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.29
> ### (2025-09-16)
> 
> * Update balena-io/balena-cli to v22.4.4 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.28
> ### (2025-09-16)
> 
> * Update aws/aws-cli to v2.30.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.27
> ### (2025-09-15)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.40 [balena-renovate[bot]]
> 

</details>

# v6.6.5
## (2025-09-16)


<details>
<summary> Update layers/meta-balena to e56962514ac0f10e17406bfc1b1f2b2612d4fe5d [balena-renovate[bot]] </summary>

> ## meta-balena-6.6.5
> ### (2025-09-15)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 3e61af4 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.35
>> #### (2025-09-15)
>> 
>> * Update balena-io/balena-cli to v22.4.4 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.34
>> #### (2025-09-15)
>> 
>> * worker: extend total flashing timeout to 25 minutes [Alex Gonzalez]
>> 
>> ### leviathan-2.36.33
>> #### (2025-09-15)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.32
>> #### (2025-09-11)
>> 
>> * Core: worker: remove exponential backoff on flash status check [Ryan Cooke]
>> 
>> ### leviathan-2.36.31
>> #### (2025-09-10)
>> 
>> * Update balena-io/balena-cli to v22.4.3 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.30
>> #### (2025-09-10)
>> 
>> * Update balena-io/balena-cli to v22.4.2 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.29
>> #### (2025-09-08)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.28
>> #### (2025-09-02)
>> 
>> * Update balena-io/balena-cli to v22.4.1 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.27
>> #### (2025-09-02)
>> 
>> * Update balena-io/balena-cli to v22.4.0 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.26
>> #### (2025-09-02)
>> 
>> * Update balena-io/balena-cli to v22.3.4 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.25
>> #### (2025-09-02)
>> 
>> * Update balena-io/balena-cli to v22.3.3 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.24
>> #### (2025-09-02)
>> 
>> * Update balena-io/balena-cli to v22.3.1 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.23
>> #### (2025-09-01)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.22
>> #### (2025-08-29)
>> 
>> * Update balena-io/balena-cli to v22.3.0 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.21
>> #### (2025-08-25)
>> 
>> * Update balena-os/leviathan-worker to v2.10.6 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.20
>> #### (2025-08-25)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.19
>> #### (2025-08-18)
>> 
>> * Update balena-os/leviathan-worker to v2.10.5 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.18
>> #### (2025-08-18)
>> 
>> * Update balena-os/leviathan-worker to v2.10.4 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.17
>> #### (2025-08-18)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.6.4
## (2025-09-13)


<details>
<summary> Update layers/meta-balena to c5f4f2f4b7f7b9987479a4bc4346277d20b7ff1c [balena-renovate[bot]] </summary>

> ## meta-balena-6.6.4
> ### (2025-09-03)
> 
> * Fail if IOMMU is disabled on secure boot systems [Michal Toman]
> 
> ## meta-balena-6.6.3
> ### (2025-08-29)
> 
> * recipes-connectivity/libnss-ato: Do not hardcode the homedir for user root [Florin Sarbu]
> 
> ## meta-balena-6.6.2
> ### (2025-08-26)
> 
> * linux-firmware: Ensure Intel AX210 firmware can be installed [Alexandru Costache]
> 
> ## meta-balena-6.6.1
> ### (2025-08-25)
> 
> * Remove the AX102 requirement for secure boot tests [Kyle Harding]
> 
> ## meta-balena-6.6.0
> ### (2025-08-23)
> 
> * minor: remove ssh service from os-config.json [Edwin Joassart]
> 

</details>

# v6.5.55+rev13
## (2025-09-13)


<details>
<summary> Update balena-yocto-scripts to 4ea0596b9497846b61bc62f6df87b790128297e7 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.26
> ### (2025-09-13)
> 
> * Update aws/aws-cli to v2.30.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.25
> ### (2025-09-13)
> 
> * Update actions/create-github-app-token action to v2.1.4 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.24
> ### (2025-09-12)
> 
> * Update GitHub Actions [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.23
> ### (2025-09-11)
> 
> * Update aws/aws-cli to v2.30.0 [balena-renovate[bot]]
> 

</details>

# v6.5.55+rev12
## (2025-09-13)

* Update layers/poky to ad403d6f6fe24a37a7d62c29d9df79adaeed7e53 [balena-renovate[bot]]

# v6.5.55+rev11
## (2025-09-11)


<details>
<summary> Update balena-yocto-scripts to fcf64ffbb43f40b397b6ff6c03522ff2787f2f6d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.22
> ### (2025-09-11)
> 
> * Update aws/aws-cli to v2.29.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.21
> ### (2025-09-10)
> 
> * Update balena-io/balena-cli to v22.4.3 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.20
> ### (2025-09-08)
> 
> * Update aws/aws-cli to v2.28.26 [balena-renovate[bot]]
> 

</details>

# v6.5.55+rev10
## (2025-09-10)

* Update layers/meta-compulab to de3d77baf46a8adf1c7e39e41c7070415692aa30 [balena-renovate[bot]]

# v6.5.55+rev9
## (2025-09-09)

* Update layers/meta-compulab to cbecda0e3f33169f651996de9880efe7a5358098 [balena-renovate[bot]]

# v6.5.55+rev8
## (2025-09-08)


<details>
<summary> Update balena-yocto-scripts to 99fda7aeef94ebc3dbb66a9a0920002d5003dc8e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.19
> ### (2025-09-08)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.18
> ### (2025-09-04)
> 
> * Update aws/aws-cli to v2.28.24 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.17
> ### (2025-09-04)
> 
> * Update actions/github-script action to v8 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.16
> ### (2025-09-04)
> 
> * Update aws/aws-cli to v2.28.23 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.15
> ### (2025-09-04)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.37 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.14
> ### (2025-09-03)
> 
> * Update aws-actions/configure-aws-credentials action to v5 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.13
> ### (2025-09-03)
> 
> * Update balena-io/balena-cli to v22.4.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.12
> ### (2025-09-02)
> 
> * Update aws/aws-cli to v2.28.22 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.11
> ### (2025-09-02)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.35 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.10
> ### (Invalid date)
> 
> * Update balena-io/balena-cli to v22.3.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.9
> ### (Invalid date)
> 
> * Update balena-io/upload-balena-release-asset action to v0.1.5 [balena-renovate[bot]]
> 

</details>

# v6.5.55+rev7
## (2025-08-30)


<details>
<summary> Update balena-yocto-scripts to 5e0136af5bcb7074b7d49de3e2dd3f8a5abcb1e6 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.8
> ### (Invalid date)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.31 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.7
> ### (2025-08-29)
> 
> * Update aws/aws-cli to v2.28.21 [balena-renovate[bot]]
> 

</details>

# v6.5.55+rev6
## (2025-08-27)

* recipes-core/images/balena-image-initramfs: remove migrate and recovery modules [Alexandru Costache]

# v6.5.55+rev5
## (2025-08-27)


<details>
<summary> Update balena-yocto-scripts to 488e344cd11e0aa8ca9ff0bdbfd365704910461e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.6
> ### (2025-08-26)
> 
> * Update aws/aws-cli to v2.28.18 [balena-renovate[bot]]
> 

</details>

# v6.5.55+rev4
## (2025-08-25)


<details>
<summary> Update balena-yocto-scripts to 9750eaaa4239081b6231a24d7df7e8e3c07da8cf [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.5
> ### (2025-08-25)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.5.55+rev3
## (2025-08-24)

* Update layers/meta-compulab-bsp to 244b352f3923145009dfa6c50eded0e7c5cad3a7 [balena-renovate[bot]]

# v6.5.55+rev2
## (2025-08-23)

* Update layers/meta-cyclonedx to 175bc45b40ea2da00baefb5b532176694d70596d [balena-renovate[bot]]

# v6.5.55+rev1
## (2025-08-23)


<details>
<summary> Update balena-yocto-scripts to db2ff5e0c3c5fa09ea62a166365ea1fe9e946c7a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.4
> ### (2025-08-22)
> 
> * Update aws/aws-cli to v2.28.16 [balena-renovate[bot]]
> 

</details>

# v6.5.55
## (2025-08-22)


<details>
<summary> Update layers/meta-balena to 1f56b4f65c8d1ea00b1b1541d86ed0ba50d833cd [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.55
> ### (2025-08-22)
> 
> * patch: add metadata to improve balena-engine cve tracking [Edwin Joassart]
> 

</details>

# v6.5.54
## (2025-08-22)


<details>
<summary> Update layers/meta-balena to 5486f64f0f557e2968c198d32cdbf225123798ea [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.54
> ### (2025-08-21)
> 
> * recipes-connectivity/balena-proxy-config: Clean-up redsocks rules by index [Alexandru Costache]
> 

</details>

# v6.5.53+rev6
## (2025-08-20)

* Update layers/meta-freescale to dd7a8a50025c3bc8925d59f818bafbdae4e2001c [balena-renovate[bot]]

# v6.5.53+rev5
## (2025-08-20)

* Update layers/meta-cyclonedx to 61c6b6be40daa132beef72a3e04dc97337ef17c1 [balena-renovate[bot]]

# v6.5.53+rev4
## (2025-08-20)

* Update layers/poky to 39df9602b1c0339519be81d1cba9a4a25379309a [balena-renovate[bot]]

# v6.5.53+rev3
## (2025-08-20)


<details>
<summary> Update balena-yocto-scripts to fc8c535752ed62f8c141dc792b17bffe305b5386 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.3
> ### (2025-08-20)
> 
> * Update aws/aws-cli to v2.28.13 [balena-renovate[bot]]
> 

</details>

# v6.5.53+rev2
## (2025-08-19)


<details>
<summary> Update balena-yocto-scripts to d2b30dabd4df9ded5a2d0f4250a09e2516eda209 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.2
> ### (2025-08-19)
> 
> * Update actions/checkout action to v5 [balena-renovate[bot]]
> 

</details>

# v6.5.53+rev1
## (2025-08-19)


<details>
<summary> Update balena-yocto-scripts to 75a9b5bfb8b4a4e2e305540ff39b28e7d9b41ff9 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.38.1
> ### (2025-08-18)
> 
> * Update balena-io/balena-cli to v22.2.4 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.38.0
> ### (2025-08-18)
> 
> * Split testing artifacts into individual files [Kyle Harding]
> 
> ## balena-yocto-scripts-1.37.20
> ### (2025-08-18)
> 
> * barys: default to highest priority layers for template paths [Alex Gonzalez]
> 

</details>

# v6.5.53
## (2025-08-17)


<details>
<summary> Update layers/meta-balena to b733ec53d2848f43056fe344498fad8349ce6c02 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.53
> ### (2025-08-17)
> 
> * recipes-core/packagegroup-resin: Set PACKAGE_ARCH [Alexandru Costache]
> 

</details>

# v6.5.52
## (2025-08-17)


<details>
<summary> Update layers/meta-balena to 3c6079a21f5134f57922728b869766035e4793a0 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.52
> ### (2025-08-16)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to f8b1a87 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.16
>> #### (2025-08-11)
>> 
>> * Update actions/checkout action to v5 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.15
>> #### (2025-08-11)
>> 
>> * Update actions/checkout digest to 08eba0b [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.14
>> #### (2025-08-11)
>> 
>> * core/lib: Specify partition index for a TX2 NX based device type [Alexandru]
>> 
>> ### leviathan-2.36.13
>> #### (2025-08-11)
>> 
>> * Update balena-os/leviathan-worker to v2.10.3 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.12
>> #### (2025-08-11)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.11
>> #### (2025-08-11)
>> 
>> * Update balena-os/leviathan-worker to v2.10.2 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.10
>> #### (2025-08-11)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.9
>> #### (2025-08-09)
>> 
>> * Update balena-io/balena-cli to v22.2.4 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.8
>> #### (2025-08-08)
>> 
>> * Update balena-io/balena-cli to v22.2.3 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.7
>> #### (2025-08-07)
>> 
>> * Update balena-os/leviathan-worker to v2.10.1 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.6
>> #### (2025-08-06)
>> 
>> * Update balena-io/balena-cli to v22.2.2 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.5
>> #### (2025-08-06)
>> 
>> * Update balena-io/balena-cli to v22.2.1 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.4
>> #### (2025-08-05)
>> 
>> * Update balena-io/balena-cli to v22.2.0 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.3
>> #### (2025-08-04)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.51
## (2025-08-16)


<details>
<summary> Update layers/meta-balena to 5a73334fc661f78a2163d3c520b804f80890d480 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.51
> ### (2025-08-15)
> 
> * Updated contributing-device-support.md Part of https://balena.fibery.io/Work/Project/Update-Device-Support-Docs-1641 [Ryan]
> 

</details>

# v6.5.50+rev3
## (2025-08-15)


<details>
<summary> Update balena-yocto-scripts to 1063429a48f3cddc1500c574243607a067cf2f3f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.19
> ### (2025-08-15)
> 
> * Update aws/aws-cli to v2.28.10 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.37.18
> ### (2025-08-14)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.30 [balena-renovate[bot]]
> 

</details>

# v6.5.50+rev2
## (2025-08-14)


<details>
<summary> Update balena-yocto-scripts to cce76299ea245be363d7029e037ced97f26b5266 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.17
> ### (2025-08-14)
> 
> * Update actions/checkout action to v4.3.0 [balena-renovate[bot]]
> 

</details>

# v6.5.50+rev1
## (2025-08-14)


<details>
<summary> Update balena-yocto-scripts to 0aabadef9f5d614e63c5f336cffd9c06f92febbc [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.16
> ### (2025-08-13)
> 
> * Update aws/aws-cli to v2.28.9 [balena-renovate[bot]]
> 

</details>

# v6.5.50
## (2025-08-13)


<details>
<summary> Update layers/meta-balena to 1977d99e2bde7837606c3962a7f0620cb0297a95 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.50
> ### (2025-08-13)
> 
> * wpa_supplicant: Enable SAE to support WPA3 personal [Michal Toman]
> 
> ## meta-balena-6.5.49
> ### (2025-08-11)
> 
> * kernel-balena.bbclass: Remove references to disabling CONFIG_RTL8192CU [Florin Sarbu]
> 

</details>

# v6.5.48+rev14
## (2025-08-12)

* Update layers/meta-compulab to baed720ee4a14b53d73f69965b16c8ac42958273 [balena-renovate[bot]]

# v6.5.48+rev13
## (2025-08-12)


<details>
<summary> Update balena-yocto-scripts to 75df416fd02fe21ec54ae5ddeae9fdee8f13ca76 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.15
> ### (2025-08-11)
> 
> * Update actions/create-github-app-token action to v2.1.1 [balena-renovate[bot]]
> 

</details>

# v6.5.48+rev12
## (2025-08-12)

* Update layers/meta-compulab-bsp to f0138450e8fbddf1880fc2485f7af60e52256cff [balena-renovate[bot]]

# v6.5.48+rev11
## (2025-08-09)


<details>
<summary> Update balena-yocto-scripts to 0cac2709cce34581cad24a40a6e0388ece5aff5f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.14
> ### (2025-08-08)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.29 [balena-renovate[bot]]
> 

</details>

# v6.5.48+rev10
## (2025-08-09)

* Update layers/poky to 81ab000fa437ca04f584a3327b076f7a512dc6d0 [balena-renovate[bot]]

# v6.5.48+rev9
## (2025-08-07)

* Generate SBOM and VEX (cycloneDX) [Edwin Joassart]

# v6.5.48+rev8
## (2025-08-07)


<details>
<summary> Update balena-yocto-scripts to b3ac171bd72f031b9701c875650bf6bec908414d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.13
> ### (2025-08-07)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.27 [balena-renovate[bot]]
> 

</details>

# v6.5.48+rev7
## (2025-08-07)


<details>
<summary> Update balena-yocto-scripts to 6ba82990b88ae8f7118da324b35f091c30d59c33 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.12
> ### (2025-08-06)
> 
> * Update balena-io/balena-cli to v22.2.2 [balena-renovate[bot]]
> 

</details>

# v6.5.48+rev6
## (2025-08-06)


<details>
<summary> Update balena-yocto-scripts to dd107d2f1ba7e970ffe330b4ae4a3b77aa9a771a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.11
> ### (2025-08-06)
> 
> * Update balena-io/balena-cli to v22.2.0 [balena-renovate[bot]]
> 

</details>

# v6.5.48+rev5
## (2025-08-06)


<details>
<summary> Update balena-yocto-scripts to 038c41d84383f46176a2e70c84f4a0f1da4a9489 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.10
> ### (2025-08-06)
> 
> * Update aws/aws-cli to v2.28.3 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.37.9
> ### (2025-08-06)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.25 [balena-renovate[bot]]
> 

</details>

# v6.5.48+rev4
## (2025-08-05)

* Update layers/poky to f29a38bdcb908a75b8314b500802ffa651f976ed [balena-renovate[bot]]

# v6.5.48+rev3
## (2025-08-05)


<details>
<summary> Update balena-yocto-scripts to 2b90de06ab305dff1f6bd48c18ab8ad795afcf2d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.8
> ### (2025-08-05)
> 
> * Update aws/aws-cli to v2.28.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.37.7
> ### (2025-08-05)
> 
> * Update aws-actions/configure-aws-credentials action to v4.3.1 [balena-renovate[bot]]
> 

</details>

# v6.5.48+rev2
## (2025-08-04)


<details>
<summary> Update balena-yocto-scripts to bb0a3f5a47cbf6d4ab844a0f7e79e8e592ec4add [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.6
> ### (2025-08-04)
> 
> * Update docker/login-action action to v3.5.0 [balena-renovate[bot]]
> 

</details>

# v6.5.48+rev1
## (2025-08-02)


<details>
<summary> Update balena-yocto-scripts to 55b75b126ca901718a3c1037625b5f6ce51105a4 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.5
> ### (2025-08-02)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.24 [balena-renovate[bot]]
> 

</details>

# v6.5.48
## (2025-08-02)


<details>
<summary> Update layers/meta-balena to 0dd9f8e4c8a32a503723375bc4a87c557d57f356 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.48
> ### (2025-08-02)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 9df0f9b [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.36.2
>> #### (2025-08-01)
>> 
>> * Core: sdk: Fix error handling on fetchOS function [Ryan Cooke]
>> 
>> ### leviathan-2.36.1
>> #### (2025-08-01)
>> 
>> * Update balena-io/balena-cli to v22.1.5 [balena-renovate[bot]]
>> 
>> ### leviathan-2.36.0
>> #### (2025-08-01)
>> 
>> * Core: worker: update flashing method to use native fetch API [Ryan Cooke]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.47+rev5
## (2025-08-01)


<details>
<summary> Update balena-yocto-scripts to 8f07b79ad394dda3bda659ff6071fdaaddd66711 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.4
> ### (2025-08-01)
> 
> * Update balena-io/balena-cli to v22.1.5 [balena-renovate[bot]]
> 

</details>

# v6.5.47+rev4
## (2025-08-01)


<details>
<summary> Update balena-yocto-scripts to 812fd7e6368327bf33e5804163d1d44f342b61d8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.3
> ### (2025-08-01)
> 
> * Update aws/aws-cli to v2.28.0 [balena-renovate[bot]]
> 

</details>

# v6.5.47+rev3
## (2025-07-31)

* Update layers/poky to 1ccf83e5d561a2876ea648cc3505ab35511a2c0d [balena-renovate[bot]]

# v6.5.47+rev2
## (2025-07-31)


<details>
<summary> Update balena-yocto-scripts to 9ec4338c920bd879391ea88ce0c7c49913e79e05 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.2
> ### (Invalid date)
> 
> * Update aws/aws-cli to v2.27.63 [balena-renovate[bot]]
> 

</details>

# v6.5.47+rev1
## (2025-07-30)


<details>
<summary> Update balena-yocto-scripts to 575f02fd52e58152aa67cb2fe1a61c9064d7fb55 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.1
> ### (2025-07-29)
> 
> * Update aws/aws-cli to v2.27.61 [balena-renovate[bot]]
> 

</details>

# v6.5.47
## (2025-07-29)


<details>
<summary> Update layers/meta-balena to 542cca8a05d671b349d4d07be2d9bf086fe3781e [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.47
> ### (2025-07-29)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to b33ddb7 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.35.3
>> #### (2025-07-28)
>> 
>> * Bind mount private contracts in the core service [Kyle Harding]
>> 
>> ### leviathan-2.35.2
>> #### (2025-07-28)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.46
## (2025-07-25)


<details>
<summary> Update layers/meta-balena to 8bccad64cb05970bb0d202676b5b6c5e52e3ca89 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.46
> ### (2025-07-25)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 353d77d [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.35.1
>> #### (2025-07-24)
>> 
>> * Ensure we always pass the BALENA_ARCH worker build arg [Kyle Harding]
>> 
>> ### leviathan-2.35.0
>> #### (2025-07-24)
>> 
>> * Core: worker: use polling to track flashing [Ryan Cooke]
>> 
>> ### leviathan-2.34.4
>> #### (2025-07-24)
>> 
>> * Update balena-io/balena-cli to v22.1.4 [balena-renovate[bot]]
>> 
>> ### leviathan-2.34.3
>> #### (2025-07-24)
>> 
>> * tests/e2e: switch to self hosted runners [Ryan Cooke]
>> 
>> ### leviathan-2.34.2
>> #### (2025-07-23)
>> 
>> * Update core/contracts digest to fc76558 [balena-renovate[bot]]
>> 
>> ### leviathan-2.34.1
>> #### (2025-07-23)
>> 
>> * Update balena-os/leviathan-worker to v2.10.0 [balena-renovate[bot]]
>> 
>> ### leviathan-2.34.0
>> #### (2025-07-22)
>> 
>> * Prefer image pull when running from GitHub Actions [Kyle Harding]
>> * Publish core and client docker images to ghcr.io [Kyle Harding]
>> 
>> ### leviathan-2.33.9
>> #### (2025-07-22)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.33.8
>> #### (Invalid date)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.33.7
>> #### (2025-06-23)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.33.6
>> #### (2025-06-23)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.33.5
>> #### (2025-06-19)
>> 
>> * Update docker/setup-buildx-action digest to e468171 [balena-renovate[bot]]
>> 
>> ### leviathan-2.33.4
>> #### (2025-06-19)
>> 
>> * Update balena-io/balena-cli to v22.1.1 [balena-renovate[bot]]
>> 
>> ### leviathan-2.33.3
>> #### (2025-06-16)
>> 
>> * Update balena-io/balena-cli to v22.1.0 [balena-renovate[bot]]
>> 
>> ### leviathan-2.33.2
>> #### (2025-06-16)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.45+rev4
## (2025-07-25)


<details>
<summary> Update balena-yocto-scripts to 31279c7fb29974fd2238f2ad78649acf8c3ab082 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.37.0
> ### (2025-07-24)
> 
> * Use the leviathan action from the submodule in meta-balena [Kyle Harding]
> 
> ## balena-yocto-scripts-1.36.21
> ### (2025-07-24)
> 
> * upload hostapp artifacts: include encrypted manifest [Ryan Cooke]
> 

</details>

# v6.5.45+rev3
## (2025-07-24)


<details>
<summary> Update balena-yocto-scripts to dfc70e70fb6758de592d3cad7531d2f1241cfdcf [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.20
> ### (2025-07-24)
> 
> * Update balena-os/leviathan action to v2.34.4 [balena-renovate[bot]]
> 

</details>

# v6.5.45+rev2
## (2025-07-24)

* Switch meta-compulab-bsp to kirkstone [Florin Sarbu]

# v6.5.45+rev1
## (2025-07-24)


<details>
<summary> Update balena-yocto-scripts to 80684fb1a29b96849b2d8bf6693ea1eb2d3f9acb [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.19
> ### (2025-07-23)
> 
> * Update aws/aws-cli to v2.27.58 [balena-renovate[bot]]
> 

</details>

# v6.5.45
## (2025-07-24)


<details>
<summary> Update layers/meta-balena to 5f7be9b1ce225e8dba13c08bb862cacf376e9424 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.45
> ### (2025-07-23)
> 
> * grub-conf: Don't sign non-luks grub.cfg [Michal Toman]
> 

</details>

# v6.5.44+rev14
## (2025-07-23)


<details>
<summary> Update balena-yocto-scripts to f4f2a60ca96b6e2cf3a7fd941ad072fc29b21da9 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.18
> ### (2025-07-23)
> 
> * Update aws/aws-cli to v2.27.57 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.36.17
> ### (2025-07-23)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.23 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.36.16
> ### (2025-07-22)
> 
> * Update balena-io/balena-cli to v22.1.4 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev13
## (2025-07-22)


<details>
<summary> Update balena-yocto-scripts to ac8bf9a8455eba585a71a512f47e4d5b1b4ab0ca [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.15
> ### (2025-07-22)
> 
> * Update balena-os/leviathan action to v2.34.0 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev12
## (2025-07-22)


<details>
<summary> Update balena-yocto-scripts to 10be3067ac041b8ad965b774c86c48c11bd3a4ac [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.14
> ### (2025-07-22)
> 
> * Update aws/aws-cli to v2.27.56 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.36.13
> ### (2025-07-22)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.22 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.36.12
> ### (2025-07-21)
> 
> * Update balena-io/balena-cli to v22.1.3 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev11
## (2025-07-21)

* Update layers/meta-openembedded to 06fc0278f10d630838d703dde707bbf0e2999873 [balena-renovate[bot]]

# v6.5.44+rev10
## (2025-07-21)


<details>
<summary> Update balena-yocto-scripts to 91e8f9506150d9a944717d4d7b77e382c9d4e8ca [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.11
> ### (2025-07-21)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev9
## (2025-07-19)


<details>
<summary> Update balena-yocto-scripts to a78462c0fcb2f580b80734d9a0900cc72fa180f2 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.10
> ### (2025-07-19)
> 
> * Update aws/aws-cli to v2.27.55 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev8
## (2025-07-18)


<details>
<summary> Update balena-yocto-scripts to 7b93474962f3c9ebd516402869077a4aad560834 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.9
> ### (2025-07-18)
> 
> * Update unfor19/install-aws-cli-action digest to f5b46b7 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev7
## (2025-07-18)


<details>
<summary> Update balena-yocto-scripts to 9d6705528d41d637d2e9291978b682cb856a4f65 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.8
> ### (2025-07-17)
> 
> * Update aws/aws-cli to v2.27.54 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev6
## (2025-07-17)


<details>
<summary> Update balena-yocto-scripts to 972d8235cfde35394f24df80486c6e8ba5e056e5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.7
> ### (2025-07-16)
> 
> * Update aws/aws-cli to v2.27.53 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.36.6
> ### (2025-07-16)
> 
> * Update aws/aws-cli to v2.27.52 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev5
## (2025-07-16)


<details>
<summary> Update balena-yocto-scripts to 9ca780a7bda76f50ce9527fc2bb062115e2594bf [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.5
> ### (2025-07-15)
> 
> * Update aws/aws-cli to v2.27.51 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev4
## (2025-07-15)

* Update layers/poky to 4ee43d7d686836b27d4f6c075915b7a2e14db997 [balena-renovate[bot]]

# v6.5.44+rev3
## (2025-07-15)


<details>
<summary> Update balena-yocto-scripts to 145071d2de92dfc79e548b5ef8810cd30afd0f43 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.4
> ### (2025-07-15)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.21 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.36.3
> ### (2025-07-15)
> 
> * Update balena-io/balena-cli to v22.1.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.36.2
> ### (2025-07-10)
> 
> * Update aws/aws-cli to v2.27.50 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.36.1
> ### (2025-07-10)
> 
> * Update balena-io/upload-balena-release-asset action to v0.1.4 [balena-renovate[bot]]
> 

</details>

# v6.5.44+rev2
## (2025-07-10)

* Update layers/poky to 3171dcc835afe49ab49847bdd6bf0d6d392fad03 [balena-renovate[bot]]

# v6.5.44+rev1
## (2025-07-10)


<details>
<summary> Update balena-yocto-scripts to ccb8899d87c181fa3198a496fe1a514a93de90e5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.36.0
> ### (2025-07-09)
> 
> * minor: upload cyclonedx bom.json and vex.json as independend files [Edwin Joassart]
> * Generate SBOM and VEX (cycloneDX) [Edwin Joassart]
> 

</details>

# v6.5.44
## (2025-07-09)


<details>
<summary> Update layers/meta-balena to 4e67673a7d7d67b5fc4b6d87065b900b00d72341 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.44
> ### (2025-07-09)
> 
> * meta-balena-YOCTO_RELEASE: update bmap-tools branch name [Ryan Cooke]
> 

</details>

# v6.5.43
## (2025-07-07)


<details>
<summary> Update layers/meta-balena to 6a98d389b14082f43e6078deed2aaec990f0222e [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.43
> ### (2025-07-07)
> 
> * meta-balena-esr: fall back to current minor [Ryan Cooke]
> 

</details>

# v6.5.42+rev3
## (2025-07-06)

* Update layers/meta-openembedded to 058249f9a836e3aa866436aa6e37d6d48ff768fd [balena-renovate[bot]]

# v6.5.42+rev2
## (2025-07-04)


<details>
<summary> Update balena-yocto-scripts to 76b9918f23e4b100bef64a2ce4ecb3bca70ee5fa [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.35.5
> ### (2025-07-04)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.5.42+rev1
## (2025-07-04)


<details>
<summary> Update balena-yocto-scripts to 81e74066e57a1994324bc3b4dc8e3e1390613909 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.35.4
> ### (2025-07-03)
> 
> * Update aws/aws-cli to v2.27.49 [balena-renovate[bot]]
> 

</details>

# v6.5.42
## (2025-07-03)


<details>
<summary> Update layers/meta-balena to ee3fe620d7465af3eb3cbac007b315c9cfdbd2bc [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.42
> ### (2025-07-03)
> 
> * Enable zram zstd compression for 6.12+ kernels [Florin Sarbu]
> 

</details>

# v6.5.41+rev5
## (2025-07-03)


<details>
<summary> Update balena-yocto-scripts to 598619c6eba6296f69dacf2f66eb9b7bcc9539c2 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.35.3
> ### (2025-07-03)
> 
> * Update Pin balena-io/upload-balena-release-asset action to ad48340 [balena-renovate[bot]]
> 

</details>

# v6.5.41+rev4
## (2025-07-03)


<details>
<summary> Update balena-yocto-scripts to 18462571a18f554d6003ef43f3abfe4564edace0 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.35.2
> ### (2025-07-03)
> 
> * Update balena-os/leviathan action to v2.33.8 [balena-renovate[bot]]
> 

</details>

# v6.5.41+rev3
## (2025-07-02)


<details>
<summary> Update balena-yocto-scripts to 8d43b5b5bec783ee6e65d6e784e83023139f8147 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.35.1
> ### (2025-07-02)
> 
> * workflows: yocto-build-deploy: pass RSA key if available [Alex Gonzalez]
> * workflows: yocto-build-deploy: deploy RPI locking artifacts as assets if available [Alex Gonzalez]
> * balena-deploy: compress RPI secure boot locking artifacts [Alex Gonzalez]
> 

</details>

# v6.5.41+rev2
## (2025-07-02)


<details>
<summary> Update balena-yocto-scripts to fe84fecc16b4461a562f6987f8f00d700e9800a8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.35.0
> ### (2025-07-02)
> 
> * Remove .img and .img.zip files from hostapp artifacts [Kyle Harding]
> * Remove old manual uploads of licenses and changelog [Kyle Harding]
> * Upload release assets to hostapp on merge [Kyle Harding]
> 

</details>

# v6.5.41+rev1
## (2025-07-02)


<details>
<summary> Update contracts to fc76558c384c10bf228b10909eca346ee9d6b564 [balena-renovate[bot]] </summary>

> ## contracts-2.0.137
> ### (2025-07-02)
> 
> * hw.device-type: Update J4012 device type name [Alexandru]
> 

</details>

# v6.5.41
## (2025-07-02)


<details>
<summary> Update layers/meta-balena to ed8866d6a0b4de8bb40dfd35fbdd465c8814bb57 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.41
> ### (2025-07-02)
> 
> * Update outdated context of efitools patches [Florin Sarbu]
> 

</details>

# v6.5.40+rev4
## (2025-07-02)


<details>
<summary> Update balena-yocto-scripts to 654190bb76676ef6cd25f50791ec6ce678eae789 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.15
> ### (2025-07-01)
> 
> * Update aws/aws-cli to v2.27.47 [balena-renovate[bot]]
> 

</details>

# v6.5.40+rev3
## (2025-07-01)

* Update layers/meta-compulab-bsp to c77e4fa9eaef554929e339703468f6457d24c488 [balena-renovate[bot]]

# v6.5.40+rev2
## (2025-07-01)


<details>
<summary> Update balena-yocto-scripts to 0a17c0b8f820a88f8e070c9880ca961094de7328 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.14
> ### (Invalid date)
> 
> * Update aws/aws-cli to v2.27.46 [balena-renovate[bot]]
> 

</details>

# v6.5.40+rev1
## (2025-06-28)

* Update layers/poky to 78c9cb3eaf071932567835742608404d5ce23cc4 [balena-renovate[bot]]

# v6.5.40
## (2025-06-27)


<details>
<summary> Update layers/meta-balena to 39e4434dbaaf6b15e5487740c51d3f1a17cb530f [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.40
> ### (2025-06-26)
> 
> * busybox: add conv support in dd [Alex Gonzalez]
> * initrdscripts: cryptsetup-efi-tmp: use common encrypted partition asserts [Alex Gonzalez]
> * os-helpers-fs: move logic to assert luks encrypted partitions [Alex Gonzalez]
> * initrdscripts: migrate: use an estimated compressed size for raw image [Alex Gonzalez]
> * os-helpers-fs: add a function to estimate zram compression sizes [Alex Gonzalez]
> 

</details>

# v6.5.39+rev6
## (2025-06-27)


<details>
<summary> Update balena-yocto-scripts to 88de5690d31ba3bd1c9fb661b59e538785eadaec [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.13
> ### (2025-06-26)
> 
> * Update aws/aws-cli to v2.27.44 [balena-renovate[bot]]
> 

</details>

# v6.5.39+rev5
## (2025-06-26)

* Update layers/meta-compulab to e8bb0006fcc0e82dcfd6f82530073a2c76c0dfca [balena-renovate[bot]]

# v6.5.39+rev4
## (2025-06-26)


<details>
<summary> Update balena-yocto-scripts to 6a62b91cf338fc28febdf26e7d72df329930a943 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.12
> ### (2025-06-25)
> 
> * Update aws/aws-cli to v2.27.43 [balena-renovate[bot]]
> 

</details>

# v6.5.39+rev3
## (2025-06-23)


<details>
<summary> Update balena-yocto-scripts to 99e2c109c9b735bc6bee097b7de517d2f876555a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.11
> ### (2025-06-23)
> 
> * Update balena-os/leviathan action to v2.33.7 [balena-renovate[bot]]
> 

</details>

# v6.5.39+rev2
## (2025-06-23)


<details>
<summary> Update balena-yocto-scripts to de58928838ce21f8534efd428d3825da1f29f77e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.10
> ### (2025-06-23)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.5.39+rev1
## (2025-06-21)

* Update layers/poky to 52b3a3b7c59215afcaa2e4e4508f86b359374f3e [balena-renovate[bot]]

# v6.5.39
## (2025-06-21)


<details>
<summary> Update layers/meta-balena to 3fb88b23e141d1177729937f08562e2a086fdbc1 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.39
> ### (2025-06-20)
> 
> * workflows: remove Jetson Xavier AGX [Alex Gonzalez]
> 

</details>

# v6.5.38+rev8
## (2025-06-21)


<details>
<summary> Update balena-yocto-scripts to 1e29b4fb3762d557e3a5883329fcced76815ca7c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.9
> ### (2025-06-21)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.20 [balena-renovate[bot]]
> 

</details>

# v6.5.38+rev7
## (2025-06-21)


<details>
<summary> Update balena-yocto-scripts to f34dc1bb455189c3c4ba12ea089c64a76a4c06c3 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.8
> ### (2025-06-20)
> 
> * Update aws/aws-cli to v2.27.40 [balena-renovate[bot]]
> 

</details>

# v6.5.38+rev6
## (2025-06-20)


<details>
<summary> Update balena-yocto-scripts to 6794e1b259860c5881c65856f2f51294711f5d79 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.7
> ### (2025-06-20)
> 
> * Update balena-os/leviathan action to v2.33.5 [balena-renovate[bot]]
> 

</details>

# v6.5.38+rev5
## (2025-06-20)


<details>
<summary> Update balena-yocto-scripts to cc79c251d6f033344d81ffd649ae8b5e28e4d156 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.6
> ### (2025-06-20)
> 
> * Update aws/aws-cli to v2.27.39 [balena-renovate[bot]]
> 

</details>

# v6.5.38+rev4
## (2025-06-19)


<details>
<summary> Update balena-yocto-scripts to 120d062f60dbaa5c6b43b56ed71478cdb584498b [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.5
> ### (2025-06-19)
> 
> * Update balena-io/balena-cli to v22.1.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.34.4
> ### (2025-06-18)
> 
> * prepare deflate artifacts even on PRs [Ryan Cooke]
> 

</details>

# v6.5.38+rev3
## (2025-06-18)


<details>
<summary> Update balena-yocto-scripts to 12e1c0ebd66b9e6813979ab4ee291512f2d7365b [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.3
> ### (2025-06-17)
> 
> * Update aws/aws-cli to v2.27.37 [balena-renovate[bot]]
> 

</details>

# v6.5.38+rev2
## (2025-06-16)


<details>
<summary> Update balena-yocto-scripts to f3a61f951205e7c0cfe5e60a07012d4e16b3ac96 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.2
> ### (2025-06-16)
> 
> * Update balena-os/leviathan action to v2.33.3 [balena-renovate[bot]]
> 

</details>

# v6.5.38+rev1
## (2025-06-14)

* Update layers/poky to 58c95e1d4c44d54eee44a3503371b4f672790897 [balena-renovate[bot]]

# v6.5.38
## (2025-06-13)


<details>
<summary> Update layers/meta-balena to a9448144a03697610d9906fb6d689e64ca5a681a [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.38
> ### (2025-06-12)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 473af4b [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.33.1
>> #### (2025-06-10)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.33.0
>> #### (2025-06-10)
>> 
>> * minor: Upgrade Typedoc to v0.26.11 [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.32.9
>> #### (2025-06-09)
>> 
>> * Update balena-os/leviathan-worker to v2.9.60 [balena-renovate[bot]]
>> 
>> ### leviathan-2.32.8
>> #### (2025-06-09)
>> 
>> * Update balena-io/balena-cli to v22.0.6 [balena-renovate[bot]]
>> 
>> ### leviathan-2.32.7
>> #### (2025-06-09)
>> 
>> * core/lib: Specify partition indexes for Jetson Nano eMMC and JN30B Nano [Alexandru]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.37+rev6
## (2025-06-13)

* Update layers/meta-compulab to 7269b648135f3a2e046abd0b3f0c1092f44495ab [balena-renovate[bot]]

# v6.5.37+rev5
## (2025-06-13)


<details>
<summary> Update balena-yocto-scripts to 63d8277e363468c468a88012949e8d38e1d5b5d4 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.34.1
> ### (2025-06-12)
> 
> * Update aws/aws-cli to v2.27.35 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.34.0
> ### (2025-06-12)
> 
> * Remove docker-image deploy type and only upload artifacts when needed [Kyle Harding]
> * Update all jobs to use new artifact format and paths [Kyle Harding]
> * Split artifact uploads into hostapp and testing artifacts [Kyle Harding]
> * Refactor artifact preparation and encryption [Kyle Harding]
> * Add S3_DEPLOY_PATH environment variable [Kyle Harding]
> 
> ## balena-yocto-scripts-1.33.25
> ### (2025-06-11)
> 
> * Update aws/aws-cli to v2.27.34 [balena-renovate[bot]]
> 

</details>

# v6.5.37+rev4
## (2025-06-11)


<details>
<summary> Update balena-yocto-scripts to c386861b60d4aac0cd28c534933d97887c5b7a7c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.24
> ### (2025-06-11)
> 
> * Update balena-os/leviathan action to v2.33.1 [balena-renovate[bot]]
> 

</details>

# v6.5.37+rev3
## (2025-06-11)


<details>
<summary> Update balena-yocto-scripts to 0402d0439cfa0dcc10e24e6ad0497ba133cbe8f3 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.23
> ### (2025-06-11)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.19 [balena-renovate[bot]]
> 

</details>

# v6.5.37+rev2
## (2025-06-11)


<details>
<summary> Update balena-yocto-scripts to 48c2802ffd165f96a82e8ad8f9d96bc1ad0f17a5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.22
> ### (2025-06-10)
> 
> * Update aws/aws-cli to v2.27.33 [balena-renovate[bot]]
> 

</details>

# v6.5.37+rev1
## (2025-06-10)


<details>
<summary> Update balena-yocto-scripts to 83f575a9c0bf5111ff11f1ed44ff25800d33ee9c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.21
> ### (2025-06-10)
> 
> * Update balena-io/balena-cli to v22.1.0 [balena-renovate[bot]]
> 

</details>

# v6.5.37
## (2025-06-10)


<details>
<summary> Update layers/meta-balena to 1503c909a6164f06e503990aaf08fff30f65b39e [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.37
> ### (2025-06-09)
> 
> * Update tests/leviathan digest to 2c6c6ef [balena-renovate[bot]]
> * tests: hup: enable specifying image type [Ryan Cooke]
> 

</details>

# v6.5.36+rev5
## (2025-06-09)


<details>
<summary> Update balena-yocto-scripts to e5c7085d5cd7f4162cb87ac0a1b77a0f85358f0f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.20
> ### (2025-06-09)
> 
> * Remove deprecated poll-interval input from review-commit-action [Kyle Harding]
> 
> ## balena-yocto-scripts-1.33.19
> ### (2025-06-09)
> 
> * Update balena-os/leviathan action to v2.32.8 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.33.18
> ### (2025-06-06)
> 
> * Update aws/aws-cli to v2.27.31 [balena-renovate[bot]]
> 

</details>

# v6.5.36+rev4
## (2025-06-06)


<details>
<summary> Update balena-yocto-scripts to 27a875eedfce1dc97f1f58acae8c878f8975b7d5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.17
> ### (2025-06-06)
> 
> * Leviathan: Configure image type for hup suite [Ryan Cooke]
> 

</details>

# v6.5.36+rev3
## (2025-06-06)


<details>
<summary> Update balena-yocto-scripts to a6a270257ff9a0c7fd119de2848490a26419def0 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.16
> ### (2025-06-05)
> 
> * Update aws/aws-cli to v2.27.30 [balena-renovate[bot]]
> 

</details>

# v6.5.36+rev2
## (2025-06-05)


<details>
<summary> Update balena-yocto-scripts to a6359835067e3d0b03ee8040feeedc9f7bba35bc [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.15
> ### (2025-06-05)
> 
> * Update balena-os/leviathan action to v2.32.6 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.33.14
> ### (2025-06-04)
> 
> * Update aws/aws-cli to v2.27.29 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.33.13
> ### (2025-06-04)
> 
> * AMI deploy: remove secureboot reference from AMI name [Ryan Cooke]
> 
> ## balena-yocto-scripts-1.33.12
> ### (2025-06-03)
> 
> * Update aws/aws-cli to v2.27.28 [balena-renovate[bot]]
> 

</details>

# v6.5.36+rev1
## (2025-06-05)

* Update layers/poky to 81e0dc80d72d66b7f15a34c0da7a0a8c58809056 [balena-renovate[bot]]

# v6.5.36
## (2025-06-05)


<details>
<summary> Update layers/meta-balena to 3c38e8730a7ab77734a4f1119783a9ce7d460a05 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.36
> ### (2025-06-04)
> 
> * classes: Make sure we disable debug info for newer kernels [Florin Sarbu]
> 

</details>

# v6.5.35+rev1
## (2025-06-04)

* Update layers/meta-openembedded to 45bddd258a3d1ded925faf8389e01bb948dc7f5b [balena-renovate[bot]]

# v6.5.35
## (2025-06-03)


<details>
<summary> Update layers/meta-balena to 9f01560e2872a20b1112377f467200247eb8c5e8 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.35
> ### (2025-06-03)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 17aa86b [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.32.2
>> #### (2025-05-27)
>> 
>> * Update balena-io/balena-cli to v22 [balena-renovate[bot]]
>> 
>> ### leviathan-2.32.1
>> #### (2025-05-23)
>> 
>> * Update Lock file maintenance [balena-renovate[bot]]
>> 
>> ### leviathan-2.32.0
>> #### (2025-05-23)
>> 
>> * Remove custom compose binary installation from Make [Kyle Harding]
>> 
>> ### leviathan-2.31.111
>> #### (2025-05-23)
>> 
>> * Update balena-io/balena-cli to v21.1.14 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.110
>> #### (2025-05-23)
>> 
>> * Core: update to node 22 [Ryan Cooke]
>> 
>> ### leviathan-2.31.109
>> #### (2025-05-21)
>> 
>> * Update balena-io/balena-cli to v21.1.13 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.108
>> #### (2025-05-14)
>> 
>> * Update core/contracts digest to 417aec2 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.107
>> #### (2025-05-06)
>> 
>> * Update balena-io/balena-cli to v21.1.11 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> * tests: update for node 22 [Ryan Cooke]
> 

</details>

# v6.5.34+rev17
## (2025-06-03)

* Update layers/meta-compulab-bsp to aceb5266817c9fec5b839301f612f5fc0829de63 [balena-renovate[bot]]

# v6.5.34+rev16
## (2025-06-03)


<details>
<summary> Update balena-yocto-scripts to 38e69f61e20f306cf37c5937f09ef5682ca8ecc8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.11
> ### (2025-06-03)
> 
> * Update aws/aws-cli to v2.27.27 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev15
## (2025-06-02)


<details>
<summary> Update balena-yocto-scripts to c7856f7dac54861eaab488c46eed1f4d6d5fdbc7 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.10
> ### (2025-06-02)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.18 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.33.9
> ### (2025-06-02)
> 
> * Update balena-io/balena-cli to v22.0.6 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev14
## (2025-06-02)


<details>
<summary> Update balena-yocto-scripts to c2233544b217374b83ac1fc21a438d2e9fd2c7b8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.8
> ### (2025-06-02)
> 
> * Update aws/aws-cli to v2.27.26 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.33.7
> ### (2025-06-02)
> 
> * Update balena-os/leviathan action to v2.32.5 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev13
## (2025-05-30)


<details>
<summary> Update balena-yocto-scripts to d1ffa042930b908a8bc38758a068e8d348ebc6de [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.6
> ### (Invalid date)
> 
> * Update product-os/review-commit-action action to v0.3.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.33.5
> ### (Invalid date)
> 
> * Update balena-io/balena-cli to v22.0.5 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev12
## (2025-05-30)


<details>
<summary> Update balena-yocto-scripts to 36cce69da58f4e7703fe94c192b68d1a75ed3368 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.4
> ### (Invalid date)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.17 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev11
## (2025-05-29)

* Update layers/poky to 3810d71ad8ee9dee94903901c87cd0b642425cd1 [balena-renovate[bot]]

# v6.5.34+rev10
## (2025-05-29)


<details>
<summary> Update balena-yocto-scripts to 2ca21a201236a14a7ab7adc9324cfc69adb01264 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.3
> ### (2025-05-29)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.16 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.33.2
> ### (2025-05-28)
> 
> * Update aws/aws-cli to v2.27.24 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.33.1
> ### (2025-05-28)
> 
> * Update balena-io/balena-cli to v22.0.1 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev9
## (2025-05-28)

* Update layers/meta-freescale to ccb66d5754fb3027670e15d33b5dd63daffaf2eb [balena-renovate[bot]]

# v6.5.34+rev8
## (2025-05-28)


<details>
<summary> Update balena-yocto-scripts to 4e3439795f4cad6905beb051e8897ef2350dfc69 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.33.0
> ### (2025-05-28)
> 
> * Make hostapp-deploy depend on a successful s3-deploy [Kyle Harding]
> 
> ## balena-yocto-scripts-1.32.30
> ### (2025-05-28)
> 
> * Update aws/aws-cli to v2.27.23 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.32.29
> ### (2025-05-27)
> 
> * Update balena-io/balena-cli to v22 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev7
## (2025-05-27)


<details>
<summary> Update balena-yocto-scripts to 3342c206376e85d0c6529087c59f020374024a82 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.28
> ### (2025-05-27)
> 
> * Update balena-os/leviathan action to v2.32.2 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev6
## (2025-05-27)


<details>
<summary> Update balena-yocto-scripts to ac04a4285f9d318bf4d93d7cb684d234dca33226 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.27
> ### (2025-05-27)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev5
## (2025-05-27)


<details>
<summary> Update balena-yocto-scripts to b6d772187d0debf4c0433a5faf4a74bd81536eeb [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.26
> ### (2025-05-26)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.12 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev4
## (2025-05-27)


<details>
<summary> Update balena-yocto-scripts to 679fc3f94f0a5a73444566942ce241b8b2d6658c [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.25
> ### (2025-05-26)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.10 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev3
## (2025-05-24)


<details>
<summary> Update balena-yocto-scripts to e91b984e6b39e277d440cf810c461e07fc8e8772 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.24
> ### (2025-05-24)
> 
> * Update balena-io/balena-cli to v21.1.14 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.32.23
> ### (2025-05-24)
> 
> * Update balena-io-examples/setup-balena-action action to v0.0.9 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.32.22
> ### (2025-05-24)
> 
> * Update balena-os/leviathan action to v2.32.1 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev2
## (2025-05-24)


<details>
<summary> Update balena-yocto-scripts to a63b6341b2830ddd045dce37070f4f6e34265a8f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.21
> ### (2025-05-24)
> 
> * Update balena-os/leviathan action to v2.31.111 [balena-renovate[bot]]
> 

</details>

# v6.5.34+rev1
## (2025-05-24)


<details>
<summary> Update balena-yocto-scripts to 00b42cc3f9d893ea071ac20acb2140b56fd851b6 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.20
> ### (2025-05-23)
> 
> * Update aws/aws-cli to v2.27.22 [balena-renovate[bot]]
> 

</details>

# v6.5.34
## (2025-05-23)


<details>
<summary> Update layers/meta-balena to 8ac612e8067ccf04a437a4213e9d0d8704c094b9 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.34
> ### (2025-05-23)
> 
> * Increases persistent logs size to 128M [Alex Gonzalez]
> 
> ## meta-balena-6.5.33
> ### (2025-05-21)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17.0.3 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.0.3
>> #### (2025-05-13)
>> 
>> * Simplify contract validation module [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.32+rev6
## (2025-05-22)


<details>
<summary> Update balena-yocto-scripts to daf7b30838848a5072a4ee76abcc86887e0f775f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.19
> ### (2025-05-22)
> 
> * Update aws/aws-cli to v2.27.20 [balena-renovate[bot]]
> 

</details>

# v6.5.32+rev5
## (2025-05-22)


<details>
<summary> Update balena-yocto-scripts to 02b5f11f0664d7af4973b08db39d64369f9bc9b5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.18
> ### (2025-05-21)
> 
> * Update balena-os/leviathan action to v2.31.109 [balena-renovate[bot]]
> 

</details>

# v6.5.32+rev4
## (2025-05-21)


<details>
<summary> Update balena-yocto-scripts to 3d4ec4c2be47f26fdd25a4b7e4596845fbb9c9f7 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.17
> ### (2025-05-21)
> 
> * Update balena-io/balena-cli to v21.1.13 [balena-renovate[bot]]
> 

</details>

# v6.5.32+rev3
## (2025-05-20)


<details>
<summary> Update balena-yocto-scripts to 653a61f905528381db2a7f893bba6c7cd19c64a0 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.16
> ### (2025-05-20)
> 
> * Update tespkg/actions-cache action to v1.9.0 [balena-renovate[bot]]
> 

</details>

# v6.5.32+rev2
## (2025-05-20)


<details>
<summary> Update balena-yocto-scripts to fcdb99d91f490ae7f304da24145f0386bfa4b722 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.15
> ### (2025-05-19)
> 
> * Update aws/aws-cli to v2.27.18 [balena-renovate[bot]]
> 

</details>

# v6.5.32+rev1
## (2025-05-19)


<details>
<summary> Update balena-yocto-scripts to 787f27f3c1650c9285603442d485a0358ead3de1 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.14
> ### (2025-05-19)
> 
> * grant actions: read permissions to jobs needing to download build artifacts [Ryan Cooke]
> 

</details>

# v6.5.32
## (2025-05-17)


<details>
<summary> Update layers/meta-balena to ea86709a93ff8615c3b28cfccedba7546ae6ba3a [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.32
> ### (2025-05-17)
> 
> * kernel-balena.bbclass: Include 802.1q VLAN driver [Michal Toman]
> 

</details>

# v6.5.31+rev5
## (2025-05-17)

* Update layers/poky to ab9a994a8cd8e06b519a693db444030999d273b7 [balena-renovate[bot]]

# v6.5.31+rev4
## (2025-05-17)


<details>
<summary> Update balena-yocto-scripts to cccd6eeca2e25a50888cd993daa82215ab960852 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.13
> ### (2025-05-17)
> 
> * Update balena-os/leviathan action to v2.31.108 [balena-renovate[bot]]
> 

</details>

# v6.5.31+rev3
## (2025-05-17)


<details>
<summary> Update balena-yocto-scripts to 842df4103631564574dcb25c92b99587cb8d0c34 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.12
> ### (2025-05-17)
> 
> * Update aws/aws-cli to v2.27.17 [balena-renovate[bot]]
> 

</details>

# v6.5.31+rev2
## (2025-05-17)


<details>
<summary> Update balena-yocto-scripts to 6474a4a9cf45c7e5a1e42a688cae819708fe15c6 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.11
> ### (2025-05-16)
> 
> * Update balena-io/balena-cli to v21.1.12 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.32.10
> ### (2025-05-16)
> 
> * Remove the old grep for build errors [Kyle Harding]
> 

</details>

# v6.5.31+rev1
## (2025-05-16)


<details>
<summary> Update balena-yocto-scripts to 11c3960c6936f32befde95e86d4415f12ab6db27 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.9
> ### (2025-05-16)
> 
> * Update aws/aws-cli to v2.27.16 [balena-renovate[bot]]
> 

</details>

# v6.5.31
## (2025-05-16)


<details>
<summary> Update layers/meta-balena to 21a27937a0c64c599316e8db0e642581b2a33bb4 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.31
> ### (2025-05-16)
> 
> * .github/workflows: Change meta-balena ref to last commit of the pull request [Florin Sarbu]
> 

</details>

# v6.5.30+rev8
## (2025-05-15)

* Update layers/meta-compulab-bsp to 4e1b8659e85a68c259e6fddb46f5b7114d7b8448 [balena-renovate[bot]]

# v6.5.30+rev7
## (2025-05-15)

* Update layers/poky to 8c0982c306cbaf9acbf93d9987f9df0dda7c536c [balena-renovate[bot]]

# v6.5.30+rev6
## (2025-05-15)


<details>
<summary> Update balena-yocto-scripts to 14ab57c116d32c17f7645c43772fc879c0bdada7 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.8
> ### (2025-05-15)
> 
> * Update aws-actions/configure-aws-credentials action to v4.2.1 [balena-renovate[bot]]
> 

</details>

# v6.5.30+rev5
## (2025-05-15)


<details>
<summary> Update balena-yocto-scripts to e246198d4dae8c6a9fbf6216991779938ea4f156 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.7
> ### (2025-05-14)
> 
> * Update aws/aws-cli to v2.27.15 [balena-renovate[bot]]
> 

</details>

# v6.5.30+rev4
## (2025-05-14)


<details>
<summary> Update balena-yocto-scripts to b4573d4f11bd961495fc7ca41db74604dcc21755 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.6
> ### (2025-05-14)
> 
> * AMI deploy: parameterise test org + use TEST api key [Ryan Cooke]
> 
> ## balena-yocto-scripts-1.32.5
> ### (2025-05-13)
> 
> * Update aws/aws-cli to v2.27.14 [balena-renovate[bot]]
> 

</details>

# v6.5.30+rev3
## (2025-05-14)


<details>
<summary> Update contracts to 417aec2b1a551295d855acd551cd810d2b69420e [balena-renovate[bot]] </summary>

> ## contracts-2.0.136
> ### (2025-05-14)
> 
> * patch: Add deprecation notice for balenalib base images [Vipul Gupta (@vipulgupta2048)]
> 
> ## contracts-2.0.135
> ### (2025-05-14)
> 
> * patch: Add deprecation notice to balenalib readme [Vipul Gupta (@vipulgupta2048)]
> 

</details>

# v6.5.30+rev2
## (2025-05-13)

* Update layers/meta-compulab to bfac07ab8bb024187fb0c843a4116b559c9ce195 [balena-renovate[bot]]

# v6.5.30+rev1
## (2025-05-13)


<details>
<summary> Update balena-yocto-scripts to d683dbb62571754d4fa56af7b07ea64a18d4aabb [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.4
> ### (2025-05-12)
> 
> * Update aws/aws-cli to v2.27.13 [balena-renovate[bot]]
> 

</details>

# v6.5.30
## (2025-05-09)


<details>
<summary> Update layers/meta-balena to 1b1b97518ab3fb4cafd9e0c51ac10622cf037008 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.30
> ### (2025-05-09)
> 
> * conf: set INIT_MANAGER to disable sysvinit scripts [Joseph Kogut]
> * openvpn: fix systemd-tmpfiles legacy path warning [Joseph Kogut]
> * common: image_types: backport nanbield+ image output naming [Joseph Kogut]
> * common: networkmanager: fix postinst script failure [Joseph Kogut]
> * common: systemd: fix QA issue [Joseph Kogut]
> * rust: Replace references to deprecated distutils python module [Joseph Kogut]
> * meta-balena-rust: add balena_ prefix to classes [Joseph Kogut]
> * resin-sanity: get datastore from event [Joseph Kogut]
> * common: bluez: bump from 5.66 to 5.72 [Joseph Kogut]
> * scarthgap: enable usrmerge distro feature [Joseph Kogut]
> * common: systemd: prepare for merged usr [Joseph Kogut]
> * common: usb-modeswitch-data: prepare for merged usr [Joseph Kogut]
> * common: usb-modeswitch: prepare for merged usr [Joseph Kogut]
> * common: libnss-ato: prepare for merged usr [Joseph Kogut]
> * common: base-files: prepare for merged usr [Joseph Kogut]
> * common: peak: prepare for merged usr [Joseph Kogut]
> * meta-balena-common: add scarthgap to LAYERSERIES_COMPAT [Joseph Kogut]
> * meta-balena-rust: add scarthgap to LAYERSERIES_COMPAT [Joseph Kogut]
> * common: adjust bmaptool name for scarthgap [Joseph Kogut]
> * scarthgap: busybox: fix QA issue in patch [Joseph Kogut]
> * os-config: add checksums [Joseph Kogut]
> * bindmount: add checksums [Joseph Kogut]
> * healthdog: add checksums [Joseph Kogut]
> * fatrw: add checksums [Joseph Kogut]
> * meta-balena-scarthgap: Add integration layer [Joseph Kogut]
> 

</details>

# v6.5.29+rev3
## (2025-05-09)


<details>
<summary> Update balena-yocto-scripts to 449116e7aa0d02a3a27147d4570bc6929bc71732 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.3
> ### (2025-05-09)
> 
> * Update aws/aws-cli to v2.27.11 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.32.2
> ### (2025-05-09)
> 
> * Use GH CLI to download build artifacts [Kyle Harding]
> * Disable GHA compression for build artifacts [Kyle Harding]
> * Provide yocto scripts ref to test build pipeline [Kyle Harding]
> * Remove leviathan test suites from build artifacts [Kyle Harding]
> 

</details>

# v6.5.29+rev2
## (2025-05-09)


<details>
<summary> Update contracts to f084a7ccb2b17cfc846cc3fd348e659686e9a92e [balena-renovate[bot]] </summary>

> ## contracts-2.0.134
> ### (2025-05-07)
> 
> * Remove Ubuntu Lunar 23.04 leftovers from dotnet & python contracts [Thodoris Greasidis]
> 
> ## contracts-2.0.133
> ### (2025-05-07)
> 
> * Remove Ubuntu Xenial from supported distros [Kyle Harding]
> * Remove Ubuntu Bionic from supported distros [Kyle Harding]
> * Remove Ubuntu Focal from supported distros [Kyle Harding]
> 

</details>

# v6.5.29+rev1
## (2025-05-09)


<details>
<summary> Update balena-yocto-scripts to af5a025a8c9dd192c5470cf4ef8b9ef9a22e5572 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.32.1
> ### (2025-05-07)
> 
> * Update aws/aws-cli to v2.27.10 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.32.0
> ### (2025-05-07)
> 
> * Remove legacy Jenkins deploy scripts [Kyle Harding]
> 
> ## balena-yocto-scripts-1.31.97
> ### (2025-05-07)
> 
> * Update balena-io/balena-cli to v21.1.11 [balena-renovate[bot]]
> 

</details>

# v6.5.29
## (2025-05-09)


<details>
<summary> Update layers/meta-balena to 72bb35f5fa5b006033f2e360f7464abaed48e2c3 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.29
> ### (2025-05-08)
> 
> * tests: cloud: Don't disable DUT internet access if secureboot enabled [Ryan Cooke]
> 
> ## meta-balena-6.5.28
> ### (2025-05-07)
> 
> * Do not include in the rootfs the test binaries from the nss package [Florin Sarbu]
> 

</details>

# v6.5.27+rev2
## (2025-05-07)


<details>
<summary> Update balena-yocto-scripts to f2d6f1272fad38ea5258d773446352483caaaeea [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.96
> ### (2025-05-07)
> 
> * Update aws-actions/configure-aws-credentials action to v4.2.0 [balena-renovate[bot]]
> 

</details>

# v6.5.27+rev1
## (2025-05-07)


<details>
<summary> Update balena-yocto-scripts to 16368f7486d96d05a081c6527dbfca851536f737 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.95
> ### (2025-05-06)
> 
> * Update balena-os/leviathan action to v2.31.107 [balena-renovate[bot]]
> 

</details>

# v6.5.27
## (2025-05-06)


<details>
<summary> Update layers/meta-balena to 02e240a0bbd1d7d95c33c0f421b90923ac74fbdc [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.27
> ### (2025-05-06)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 81e581a [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.106
>> #### (2025-05-05)
>> 
>> * Update balena-io/balena-cli to v21.1.10 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.26+rev1
## (2025-05-06)


<details>
<summary> Update balena-yocto-scripts to b3c41f91831d72c2a198f86a3a7277bf845b591e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.94
> ### (2025-05-06)
> 
> * Update balena-os/leviathan action to v2.31.106 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.93
> ### (2025-05-05)
> 
> * Update aws/aws-cli to v2.27.8 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.92
> ### (2025-05-05)
> 
> * Update balena-io/balena-cli to v21.1.10 [balena-renovate[bot]]
> 

</details>

# v6.5.26
## (2025-05-06)


<details>
<summary> Update layers/meta-balena to 9d323d974c5ffd53e359d69f17fd899983aa4b54 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.26
> ### (2025-05-05)
> 
> * tests/os: Add regdb load failure test [Alexandru Costache]
> 

</details>

# v6.5.25
## (2025-05-04)


<details>
<summary> Update layers/meta-balena to 1846975cb70489cdf3fcaff507355b0eb45fd77a [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.25
> ### (2025-05-04)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 769d8e6 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.105
>> #### (Invalid date)
>> 
>> * Update core/contracts digest to a1e8b75 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.24+rev15
## (2025-05-04)


<details>
<summary> Update balena-yocto-scripts to d56cc30ad2bebfaa1b0d62be569cf98b4d845d5e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.91
> ### (2025-05-03)
> 
> * Update actions/create-github-app-token action to v2.0.6 [balena-renovate[bot]]
> 

</details>

# v6.5.24+rev14
## (2025-05-03)

* Update layers/poky to e9e862752d122945318685ff9eaf6a3090f0f961 [balena-renovate[bot]]

# v6.5.24+rev13
## (2025-05-03)


<details>
<summary> Update balena-yocto-scripts to da8e6b4ea5726dd96e35e44deacd2f18e73420e5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.90
> ### (2025-05-03)
> 
> * Update aws/aws-cli to v2.27.7 [balena-renovate[bot]]
> 

</details>

# v6.5.24+rev12
## (2025-05-03)


<details>
<summary> Update balena-yocto-scripts to aa6876601b1190c26d56eae2cd7c6074be96df31 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.89
> ### (2025-05-03)
> 
> * Update balena-os/leviathan action to v2.31.105 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.88
> ### (2025-05-02)
> 
> * Update actions/create-github-app-token action to v2.0.5 [balena-renovate[bot]]
> 

</details>

# v6.5.24+rev11
## (2025-05-02)

* recipes-kernel: Add wireless regdb recipe used with kernel 5.15 [Alexandru Costache]

# v6.5.24+rev10
## (2025-05-02)


<details>
<summary> Update balena-yocto-scripts to f82136ae1c5d5550ee18f105a5d8552433fe1932 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.87
> ### (2025-05-01)
> 
> * Update aws/aws-cli to v2.27.6 [balena-renovate[bot]]
> 

</details>

# v6.5.24+rev9
## (2025-05-01)


<details>
<summary> Update balena-yocto-scripts to 6d772f30f595a64350a9f181162c9ff86e5391e8 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.86
> ### (2025-05-01)
> 
> * Update actions/create-github-app-token action to v2.0.3 [balena-renovate[bot]]
> 

</details>

# v6.5.24+rev8
## (2025-05-01)


<details>
<summary> Update contracts to a1e8b75d3ed6714ac854a9d95cd4fc458ca33646 [balena-renovate[bot]] </summary>

> ## contracts-2.0.132
> ### (Invalid date)
> 
> * imx6ul-var-dart: Update provisioning instructions [Alexandru]
> 

</details>

# v6.5.24+rev7
## (2025-04-30)


<details>
<summary> Update balena-yocto-scripts to 253323fe40f0047619ef197482956d79a87e56af [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.85
> ### (Invalid date)
> 
> * Update actions/download-artifact digest to d3f86a1 [balena-renovate[bot]]
> 

</details>

# v6.5.24+rev6
## (2025-04-30)


<details>
<summary> Update balena-yocto-scripts to 5611862dfb0798aabb187622f7438e2846d8838b [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.84
> ### (Invalid date)
> 
> * Update aws/aws-cli to v2.27.4 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.83
> ### (2025-04-29)
> 
> * Update balena-os/leviathan action to v2.31.104 [balena-renovate[bot]]
> 

</details>

# v6.5.24+rev5
## (2025-04-29)

* Update layers/meta-compulab to eaf8c1dbc751d796d0959625d6332577fdbbe504 [balena-renovate[bot]]

# v6.5.24+rev4
## (2025-04-29)

* Update layers/meta-balena-hab to 17e95295e55be4c79ecc710fda3cf4db5d88f597 [balena-renovate[bot]]

# v6.5.24+rev3
## (2025-04-29)


<details>
<summary> Update balena-yocto-scripts to 25548803d8872937845b7ee931e83a2e722cc9d9 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.82
> ### (2025-04-28)
> 
> * Update aws/aws-cli to v2.27.3 [balena-renovate[bot]]
> 

</details>

# v6.5.24+rev2
## (2025-04-26)

* Update layers/meta-openembedded to e42549cef364ae09b3b7c8b64bbeab32e50f1bb0 [balena-renovate[bot]]

# v6.5.24+rev1
## (2025-04-25)


<details>
<summary> Update balena-yocto-scripts to 5e289ece9a27d50436813c7be6340c187e5fcb74 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.81
> ### (2025-04-25)
> 
> * Update aws/aws-cli to v2.27.1 [balena-renovate[bot]]
> 

</details>

# v6.5.24
## (2025-04-24)


<details>
<summary> Update layers/meta-balena to c5b8f50a26c661b11806e943ffb4c09761e3b186 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.24
> ### (2025-04-24)
> 
> * Update actions/setup-python digest to a26af69 [balena-renovate[bot]]
> 

</details>

# v6.5.23+rev2
## (2025-04-23)

* Update layers/meta-compulab to 5c75396b862cc2768001fa097d59e9b57ba87b31 [balena-renovate[bot]]

# v6.5.23+rev1
## (2025-04-23)


<details>
<summary> Update balena-yocto-scripts to b4402b3225c62cbbfc657903f161919ff4e09b52 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.80
> ### (2025-04-22)
> 
> * Update aws/aws-cli to v2.26.7 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.79
> ### (2025-04-21)
> 
> * Update aws/aws-cli to v2.26.6 [balena-renovate[bot]]
> 

</details>

# v6.5.23
## (2025-04-22)


<details>
<summary> Update layers/meta-balena to 688d07fe8d3304534022c2e28578b097d3b49379 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.23
> ### (2025-04-22)
> 
> * Update actions/setup-python digest to 8d9ed9a [balena-renovate[bot]]
> 

</details>

# v6.5.22
## (2025-04-22)


<details>
<summary> Update layers/meta-balena to ff1b4cc06eb027b8f5d51384b32cbcb01bcab6d8 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.22
> ### (2025-04-21)
> 
> * Use workflow_call for balena-generic device type tests [Kyle Harding]
> 

</details>

# v6.5.21
## (2025-04-19)


<details>
<summary> Update layers/meta-balena to 5f3124f1b6aca95eab4bcf5a422a96a907966eb6 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.21
> ### (2025-04-19)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 5ecdcd3 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.104
>> #### (2025-04-16)
>> 
>> * Update balena-os/leviathan-worker to v2.9.59 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.5.20
> ### (2025-04-19)
> 
> * kernel-balena: add aufs commit for v6.6.84 [Alex Gonzalez]
> 

</details>

# v6.5.19+rev3
## (2025-04-19)

* Update layers/poky to 6eba29d9462a5833fbd49064ea32502c8da6405c [balena-renovate[bot]]

# v6.5.19+rev2
## (2025-04-19)


<details>
<summary> Update balena-yocto-scripts to 5e33bdd77f207ccf64016feb3a30f4af05e57e96 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.78
> ### (2025-04-18)
> 
> * Update aws/aws-cli to v2.26.5 [balena-renovate[bot]]
> 

</details>

# v6.5.19+rev1
## (2025-04-17)

* Update layers/meta-compulab-bsp to 4760cd7e0a04f52330413a313008cbf197981ea1 [balena-renovate[bot]]

# v6.5.19
## (2025-04-17)


<details>
<summary> Update layers/meta-balena to 2b4c0d2d128a36ad2591babc6c2589530118b86b [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.19
> ### (2025-04-17)
> 
> * os-helpers-tpm2: Always use password protection for TPM NVRAM writes [Michal Toman]
> 

</details>

# v6.5.18+rev1
## (2025-04-15)


<details>
<summary> Update balena-yocto-scripts to 4ebe790eed9dbde36944496ee1ef14ba6bc4c5be [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.77
> ### (2025-04-15)
> 
> * Leviathan: Add aarch64 testbot fleet to worker pool [Ryan Cooke]
> 

</details>

# v6.5.18
## (2025-04-15)


<details>
<summary> Update layers/meta-balena to e3612fc15c85277a09039d53fadd4c3aa08ee647 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.18
> ### (2025-04-15)
> 
> * hostapp-update-hooks: make rollback possible when migrating to TPM NVRAM [Michal Toman]
> 

</details>

# v6.5.17+rev4
## (2025-04-15)


<details>
<summary> Update balena-yocto-scripts to e870dfae98be097dac0c0f486ae3a1f23fd7864a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.76
> ### (2025-04-14)
> 
> * Update aws/aws-cli to v2.26.2 [balena-renovate[bot]]
> 

</details>

# v6.5.17+rev3
## (2025-04-14)


<details>
<summary> Update balena-yocto-scripts to b6d2022cd4aedb63d03b40f05103ec31d01adfed [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.75
> ### (2025-04-14)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.5.17+rev2
## (2025-04-12)

* Update layers/poky to 378cd5368d34d9ed4b20c9a2c17f53dd64fc48c9 [balena-renovate[bot]]

# v6.5.17+rev1
## (2025-04-12)


<details>
<summary> Update balena-yocto-scripts to 1c9b4cbc8be5a0e1f8c56fd899adff1f23fef285 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.74
> ### (2025-04-11)
> 
> * Update aws/aws-cli to v2.26.1 [balena-renovate[bot]]
> 

</details>

# v6.5.17
## (2025-04-12)


<details>
<summary> Update layers/meta-balena to c2846896f832365bb2205d75d509fe69e034385f [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.17
> ### (2025-04-09)
> 
> * tests: os: secureboot: update kernel-module-build to v3.0.2 [Alex Gonzalez]
> * tests: secureboot: adapt kernel modules test to private device types [Alex Gonzalez]
> 
> ## meta-balena-6.5.16
> ### (2025-04-09)
> 
> * os-helpers: tpm_nvram_store_passphrase: remove tpm2_shutdown [Joseph Kogut]
> 
> ## meta-balena-6.5.15
> ### (2025-04-09)
> 
> * initrdscripts: mount securityfs in migrate script [Michal Toman]
> 
> ## meta-balena-6.5.14
> ### (2025-04-09)
> 
> * tests: whitelist extra PCR2 events by default [Michal Toman]
> 
> ## meta-balena-6.5.13
> ### (2025-04-09)
> 
> 
> <details>
> <summary> Update balena-supervisor to v17 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-17.0.2
>> #### (2025-04-02)
>> 
>> * Fix search for app leftover locks [Felipe Lalanne]
>> 
>> ### balena-supervisor-17.0.1
>> #### (2025-03-25)
>> 
>> * Clarify firewall docs on behavior with host network containers [Christina Ying Wang]
>> 
>> ### balena-supervisor-17.0.0
>> #### (2025-03-24)
>> 
>> * Add Docker network label if custom ipam config [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.12.9
>> #### (2025-03-20)
>> 
>> * Start a dependent if all dependencies are started [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.12.8
>> #### (2025-03-12)
>> 
>> * Remove GOT retries on state poll [Felipe Lalanne]
>> * Ensure poll socket timeout is defined early [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.5.12
> ### (2025-04-08)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to b8e76d7 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.103
>> #### (2025-04-08)
>> 
>> * Add kernel headers artifacts [Alex Gonzalez]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.5.11
> ### (2025-04-08)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 8b32739 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.102
>> #### (2025-04-07)
>> 
>> * Update core/contracts digest to 34033e6 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.101
>> #### (2025-04-07)
>> 
>> * Update balena-io/balena-cli to v21.1.9 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.100
>> #### (2025-04-02)
>> 
>> * Update core/contracts digest to d077818 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.99
>> #### (2025-04-02)
>> 
>> * Update balena-io/balena-cli to v21.1.4 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.98
>> #### (2025-04-01)
>> 
>> * Update balena-io/balena-cli to v21.1.3 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.97
>> #### (2025-04-01)
>> 
>> * Update balena-os/leviathan-worker to v2.9.58 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.96
>> #### (2025-03-27)
>> 
>> * Improve device selection logs [Alex Gonzalez]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.5.10
> ### (2025-04-08)
> 
> * resin-init-flasher: Sleep before SysRq to let shutdown properly execute if need be [Florin Sarbu]
> 
> ## meta-balena-6.5.9
> ### (2025-04-03)
> 
> * balena-unique-key: Fix dependency on /home/root/.rnd mount point [Florin Sarbu]
> 

</details>

# v6.5.8+rev7
## (2025-04-11)


<details>
<summary> Update contracts to 34033e690fc5b1c194114c3aab492036db837bd2 [balena-renovate[bot]] </summary>

> ## contracts-2.0.131
> ### (2025-04-03)
> 
> * Add EDATEC Sensing contract and logo [RayX123456]
> 

</details>

# v6.5.8+rev6
## (2025-04-11)

* Switch to using nonarch_base_libdir in the linux-balena-bootloader recipe [Florin Sarbu]
* Package the kernel modules using the nonarch_base_libdir variable instead of hardcoding the path to the modules [Florin Sarbu]

# v6.5.8+rev5
## (2025-04-11)

* Update layers/poky to d70d287a77d5026b698ac237ab865b2dafd36bb8 [balena-renovate[bot]]

# v6.5.8+rev4
## (2025-04-11)


<details>
<summary> Update balena-yocto-scripts to 4e6f14418996d814bcc2a9043a44887b508dfddd [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.73
> ### (2025-04-10)
> 
> * Update aws/aws-cli to v2.26.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.72
> ### (2025-04-09)
> 
> * Update aws/aws-cli to v2.25.14 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.71
> ### (2025-04-09)
> 
> * Update aws/aws-cli to v2.25.13 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.70
> ### (2025-04-08)
> 
> * Update balena-os/leviathan action to v2.31.103 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.69
> ### (2025-04-08)
> 
> * Update aws/aws-cli to v2.25.12 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.68
> ### (2025-04-08)
> 
> * build/barys: Fix builds for older Poky variants [Alexandru Costache]
> 
> ## balena-yocto-scripts-1.31.67
> ### (2025-04-07)
> 
> * Update balena-io/balena-cli to v21.1.9 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.66
> ### (2025-04-07)
> 
> * workflows: yocto-build-deploy: provide header files to test suite [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.31.65
> ### (2025-04-07)
> 
> * Update balena-os/leviathan action to v2.31.101 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.64
> ### (2025-04-04)
> 
> * Update aws/aws-cli to v2.25.11 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.63
> ### (2025-04-04)
> 
> * Update aws/aws-cli to v2.25.10 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.62
> ### (2025-04-04)
> 
> * Update actions/create-github-app-token action to v2.0.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.61
> ### (2025-04-03)
> 
> * Update actions/create-github-app-token action to v2 [balena-renovate[bot]]
> 

</details>

# v6.5.8+rev3
## (2025-04-03)


<details>
<summary> Update balena-yocto-scripts to fb439e5b67e9163d8b6919605c66b918b37d16e6 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.60
> ### (2025-04-03)
> 
> * Update balena-io/balena-cli to v21.1.8 [balena-renovate[bot]]
> 

</details>

# v6.5.8+rev2
## (2025-04-03)


<details>
<summary> Update balena-yocto-scripts to 8a31d49379c1088f580d60e425685d1bc4399c5a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.59
> ### (2025-04-03)
> 
> * Update balena-os/leviathan action to v2.31.100 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.58
> ### (2025-04-02)
> 
> * Update balena-io/balena-cli to v21.1.4 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.57
> ### (2025-04-01)
> 
> * Update balena-os/leviathan action to v2.31.97 [balena-renovate[bot]]
> 

</details>

# v6.5.8+rev1
## (2025-04-03)

* Update layers/poky to ccd6eee7fcc83b32278319c3526a13fe856a74bc [balena-renovate[bot]]

# v6.5.8
## (2025-04-02)


<details>
<summary> Update layers/meta-balena to 6044474909712be4847b62e03bee411337d7d967 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.8
> ### (2025-04-02)
> 
> * resin-init-flasher: Do not check exitcode of reboot, halt or poweroff [Michal Toman]
> * Replace the usage of /dev/fd/1 by /proc/self/fd/1 [Michal Toman]
> * balena-init-flasher-efi: look for kernel in both / and /tmp [Michal Toman]
> 
> ## meta-balena-6.5.7
> ### (2025-04-01)
> 
> * kernel-balena.bbclass: enable multipath TCP [Joseph Kogut]
> 

</details>

# v6.5.6
## (2025-04-02)

* Update layers/meta-freescale to 2f83b211beff98d84632b186691ca1ffda34fa6c [balena-renovate[bot]]
* Update layers/meta-balena to 116c4ecdae65da21061650c6177d35a62e9d7da9 [balena-renovate[bot]]

# v6.5.5+rev2
## (2025-03-31)


<details>
<summary> Update balena-yocto-scripts to b3341c90569dc08c0c0f843c799f7e49637969cc [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.56
> ### (2025-04-01)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.5.5+rev1
## (2025-03-31)

* Update layers/meta-compulab-bsp to e281006f6e168228d38d300cb9cffee73f8e9335 [balena-renovate[bot]]

# v6.5.5
## (2025-03-31)


<details>
<summary> Update layers/meta-balena to 0c657af51fe6209c35447ed13870dfca4e38b19b [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.5
> ### (Invalid date)
> 
> * initrdscripts: Force migration with secure boot enabled [Michal Toman]
> 

</details>

# v6.5.4+rev4
## (2025-03-30)


<details>
<summary> Update balena-yocto-scripts to 18950a768d42f7d39ebd6128a1054da6947c5eed [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.55
> ### (Invalid date)
> 
> * Update aws/aws-cli to v2.25.6 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.54
> ### (2025-03-29)
> 
> * Update balena-io/balena-cli to v21.1.3 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.53
> ### (2025-03-28)
> 
> * Update easimon/maximize-build-space digest to c28619d [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.52
> ### (2025-03-28)
> 
> * Update aws/aws-cli to v2.25.5 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.51
> ### (2025-03-28)
> 
> * Update balena-os/leviathan action to v2.31.96 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.50
> ### (2025-03-28)
> 
> * Leviathan: Allow specifying alternative image to test [Ryan Cooke]
> 

</details>

# v6.5.4+rev3
## (2025-03-28)


<details>
<summary> Update contracts to d07781855aec29f2508be51a04573b7832af8c90 [balena-renovate[bot]] </summary>

> ## contracts-2.0.130
> ### (2025-03-28)
> 
> * hw.device-type: Update links to docs for UEFI version checking [Alexandru Costache]
> 

</details>

# v6.5.4+rev2
## (2025-03-28)

* Update layers/meta-openembedded to 084df16f561ebce5aea2ae9241cc500247771ef3 [balena-renovate[bot]]

# v6.5.4+rev1
## (2025-03-28)


<details>
<summary> Update balena-yocto-scripts to 997914219e3404df25c1813dc7806badd347ac84 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.49
> ### (2025-03-27)
> 
> * Update actions/create-github-app-token action to v1.12.0 [balena-renovate[bot]]
> 

</details>

# v6.5.4
## (2025-03-28)


<details>
<summary> Update layers/meta-balena to 5393bc5f097a6e03e605abf7211625a02d11133c [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.4
> ### (2025-03-27)
> 
> * classes: kernel-balena: enable CONFIG_MEMCG_V1 when needed [Alex Gonzalez]
> 

</details>

# v6.5.3+rev1
## (2025-03-27)


<details>
<summary> Update balena-yocto-scripts to 0fd0f900fb47221150a2eb5a0c5701486f5a89a5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.48
> ### (2025-03-27)
> 
> * Update balena-io/balena-cli to v21.1.2 [balena-renovate[bot]]
> 

</details>

# v6.5.3
## (2025-03-27)


<details>
<summary> Update layers/meta-balena to a3c407781861dad26b17e718c7a5c7f1b8715184 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.3
> ### (2025-03-27)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c3c6661 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.95
>> #### (2025-03-25)
>> 
>> * Update balena-io/balena-cli to v21 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.94
>> #### (2025-03-25)
>> 
>> * Extend selection of devices to run secureboot tests [Alex Gonzalez]
>> 
>> ### leviathan-2.31.93
>> #### (2025-03-19)
>> 
>> * Update balena-io/balena-cli to v20.2.10 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.92
>> #### (2025-03-19)
>> 
>> * Update docker/setup-buildx-action digest to b5ca514 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.91
>> #### (2025-03-19)
>> 
>> * Update actions/upload-artifact digest to ea165f8 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.5.2+rev8
## (2025-03-27)


<details>
<summary> Update balena-yocto-scripts to 383e0ce7d61b752b59dd31b2e691511682191522 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.47
> ### (2025-03-27)
> 
> * Update balena-io/balena-cli to v21.1.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.46
> ### (2025-03-26)
> 
> * Update aws/aws-cli to v2.25.4 [balena-renovate[bot]]
> 

</details>

# v6.5.2+rev7
## (2025-03-26)


<details>
<summary> Update balena-yocto-scripts to 246de688aab8b8b4e92cb090acdeb4cdb4ccc4ee [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.45
> ### (2025-03-26)
> 
> * Update balena-os/leviathan action to v2.31.95 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.44
> ### (2025-03-26)
> 
> * Update tespkg/actions-cache action to v1.8.0 [balena-renovate[bot]]
> 

</details>

# v6.5.2+rev6
## (2025-03-26)

* remove non-sb test runs for iot-gate-imx8-sb [Alex Gonzalez]

# v6.5.2+rev5
## (2025-03-26)


<details>
<summary> Update balena-yocto-scripts to e6f2030bb7474fafdb876c30c105ccb3f019620f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.43
> ### (2025-03-25)
> 
> * Update balena-os/leviathan action to v2.31.94 [balena-renovate[bot]]
> 

</details>

# v6.5.2+rev4
## (2025-03-25)


<details>
<summary> Update balena-yocto-scripts to 2fbfffdbd0ec59521cb0971548432d93603f8d71 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.42
> ### (2025-03-24)
> 
> * Update aws/aws-cli to v2.25.2 [balena-renovate[bot]]
> 

</details>

# v6.5.2+rev3
## (2025-03-24)


<details>
<summary> Update balena-yocto-scripts to 5217f81e816b51d850b461da419352dfea524ee5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.41
> ### (2025-03-20)
> 
> * Update aws/aws-cli to v2.25.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.40
> ### (2025-03-20)
> 
> * Update actions/create-github-app-token action to v1.11.7 [balena-renovate[bot]]
> 

</details>

# v6.5.2+rev2
## (2025-03-20)

* Update layers/poky to b210ed67de098a78a577baf464fae569d020de62 [balena-renovate[bot]]

# v6.5.2+rev1
## (2025-03-20)


<details>
<summary> Update balena-yocto-scripts to 04eb68e3db91d0824f5876a6d51aefd4fded7786 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.39
> ### (2025-03-20)
> 
> * Update aws/aws-cli to v2.24.27 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.38
> ### (2025-03-20)
> 
> * Update balena-os/leviathan action to v2.31.93 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.37
> ### (2025-03-19)
> 
> * Update actions/download-artifact digest to 95815c3 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.36
> ### (2025-03-19)
> 
> * Update balena-os/leviathan action to v2.31.91 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.35
> ### (2025-03-19)
> 
> * Update actions/upload-artifact action to v4.6.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.34
> ### (2025-03-19)
> 
> * Update product-os/review-commit-action action to v0.2.5 [balena-renovate[bot]]
> 

</details>

# v6.5.2
## (2025-03-19)


<details>
<summary> Update layers/meta-balena to aa785e72071c7291797312d8800a4a9d8a441450 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.2
> ### (2025-03-19)
> 
> * kernel-balena: enable CONFIG_MODULE_COMPRESS as needed [Joseph Kogut]
> 

</details>

# v6.5.1+rev8
## (2025-03-19)


<details>
<summary> Update balena-yocto-scripts to 01049fdfdc3ab64c734ed00a9746d9e2522225e6 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.33
> ### (2025-03-18)
> 
> * Update aws/aws-cli to v2.24.26 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.32
> ### (2025-03-18)
> 
> * Update actions/download-artifact digest to b14cf4c [balena-renovate[bot]]
> 

</details>

# v6.5.1+rev7
## (2025-03-18)

* iot-gate-imx8-sb: use balena-cloud.com test environment [Alex Gonzalez]
* provide full paths to templates in workflows [Alex Gonzalez]

# v6.5.1+rev6
## (2025-03-18)


<details>
<summary> Update balena-yocto-scripts to aec51ff806e5d3a99e8e282f0f6c942b61029712 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.31
> ### (2025-03-17)
> 
> * Update aws/aws-cli to v2.24.25 [balena-renovate[bot]]
> 

</details>

# v6.5.1+rev5
## (2025-03-17)


<details>
<summary> Update balena-yocto-scripts to 4b227c3a9518939cd0860f062a9d4da6cbecfeef [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.30
> ### (2025-03-17)
> 
> * Update product-os/review-commit-action action to v0.2.4 [balena-renovate[bot]]
> 

</details>

# v6.5.1+rev4
## (2025-03-15)


<details>
<summary> Update balena-yocto-scripts to 67ed08ab80835b69252ca7fbe0bad7eb405ed81e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.29
> ### (2025-03-14)
> 
> * Update aws/aws-cli to v2.24.24 [balena-renovate[bot]]
> 

</details>

# v6.5.1+rev3
## (2025-03-14)


<details>
<summary> Update contracts to de98cd4040268e71693710039c7c9c91b1a07cfc [balena-renovate[bot]] </summary>

> ## contracts-2.0.129
> ### (2025-03-14)
> 
> * Mark Bookworm as the default version for Debian [Thodoris Greasidis]
> 

</details>

# v6.5.1+rev2
## (2025-03-14)


<details>
<summary> Update balena-yocto-scripts to 757eaa82595c0a0570be90cf93782f2474aa954e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.28
> ### (2025-03-14)
> 
> * Update docker/login-action action to v3.4.0 [balena-renovate[bot]]
> 

</details>

# v6.5.1+rev1
## (2025-03-14)

* Update layers/poky to dcbf2ff5dc783568ab036bd144e4e1f924823e6a [balena-renovate[bot]]

# v6.5.1
## (2025-03-14)


<details>
<summary> Update layers/meta-balena to de218895272b288458d86bcba4358eb9a9558c17 [balena-renovate[bot]] </summary>

> ## meta-balena-6.5.1
> ### (2025-03-14)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 81e7f26 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.90
>> #### (2025-02-25)
>> 
>> * Update balena-io/balena-cli to v20.2.7 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.5.0
> ### (2025-03-13)
> 
> * resin-init-flasher: Support devices using 3rd party UEFI drivers [Michal Toman]
> * efitools: Allow building an ESL from a list of hashes [Michal Toman]
> 

</details>

# v6.4.4+rev2
## (2025-03-14)


<details>
<summary> Update balena-yocto-scripts to 3d0e54aaaec762612b0aab2c710d496636619f02 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.27
> ### (2025-03-13)
> 
> * Update aws/aws-cli to v2.24.23 [balena-renovate[bot]]
> 

</details>

# v6.4.4+rev1
## (2025-03-13)


<details>
<summary> Update balena-yocto-scripts to d727c0d74901bdd22d81a0a00a97511d37d384d5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.26
> ### (2025-03-12)
> 
> * Update balena-io/balena-cli to v21.1.0 [balena-renovate[bot]]
> 

</details>

# v6.4.4
## (2025-03-12)


<details>
<summary> Update layers/meta-balena to 0d774efb495bf46ca48abb0aea94667825d74804 [balena-renovate[bot]] </summary>

> ## meta-balena-6.4.4
> ### (2025-03-12)
> 
> * Differentiate MACHINE from DEVICE_TYPE [Alex Gonzalez]
> 

</details>

# v6.4.3+rev1
## (2025-03-12)


<details>
<summary> Update balena-yocto-scripts to a292126d6c30b703b4d999deff9d9604e7ea0ec2 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.25
> ### (2025-03-11)
> 
> * Update aws/aws-cli to v2.24.22 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.24
> ### (2025-03-11)
> 
> * Update balena-io/balena-cli to v21 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.23
> ### (2025-03-11)
> 
> * workflows: yocto-build-deploy: pass device type to build [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.31.22
> ### (2025-03-10)
> 
> * Update aws/aws-cli to v2.24.21 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.21
> ### (2025-03-10)
> 
> * Update balena-io/balena-cli to v20.2.10 [balena-renovate[bot]]
> 

</details>

# v6.4.3
## (2025-03-10)


<details>
<summary> Update layers/meta-balena to 20cbd5aa6f9896b32256a2e6f68cc0b4b55a7650 [balena-renovate[bot]] </summary>

> ## meta-balena-6.4.3
> ### (2025-03-10)
> 
> * secureboot: imx: program bootloader in integrity check [Alex Gonzalez]
> * secureboot: imx: increase kernel headers required version [Alex Gonzalez]
> 

</details>

# v6.4.2+rev7
## (2025-03-10)

* Update layers/meta-balena-hab to 06e52d36548700ae3df5d214e1a2045c181c54ff [balena-renovate[bot]]

# v6.4.2+rev6
## (2025-03-10)

* Update layers/poky to d103d2df505abd76f75e75114905062503a6bcc8 [balena-renovate[bot]]

# v6.4.2+rev5
## (2025-03-10)


<details>
<summary> Update balena-yocto-scripts to bf40474f48fdf8631160849a9a636e0d172401ca [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.20
> ### (2025-03-10)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.4.2+rev4
## (2025-03-08)

* Update layers/meta-openembedded to 7e18b3fc774b7efabf9a20ae3cd6abd0e0715b59 [balena-renovate[bot]]

# v6.4.2+rev3
## (2025-03-08)


<details>
<summary> Update balena-yocto-scripts to ad7dc922b335af9440a8709237b642d904a0b795 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.19
> ### (2025-03-07)
> 
> * Update aws/aws-cli to v2.24.20 [balena-renovate[bot]]
> 

</details>

# v6.4.2+rev2
## (2025-03-08)

* Update layers/meta-openembedded to 880df90c865b57d38f1ff836fe8900c94434322f [balena-renovate[bot]]

# v6.4.2+rev1
## (2025-03-07)


<details>
<summary> Update balena-yocto-scripts to 5e21be1bd9390a46482e5e255d435de4e27b9fa7 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.18
> ### (2025-03-07)
> 
> * Update product-os/review-commit-action action to v0.2.3 [balena-renovate[bot]]
> 

</details>

# v6.4.2
## (2025-03-07)


<details>
<summary> Update layers/meta-balena to c51eede325137c7f6b5f3e01f3b9f9a39ff10ed0 [balena-renovate[bot]] </summary>

> ## meta-balena-6.4.2
> ### (2025-03-07)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.12.7 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.12.7
>> #### (2025-03-06)
>> 
>> * Release locks when removing apps [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.12.6
>> #### (2025-03-04)
>> 
>> * Log non-API errors during state poll [Felipe Lalanne]
>> * Fix target poll healthcheck [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.12.5
>> #### (2025-03-04)
>> 
>> * Decrease balenaCloud api request timeout from 15m to 59s [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.12.4
>> #### (2025-03-03)
>> 
>> * Don't revert to regular pull if delta server 401 [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.12.3
>> #### (2025-02-19)
>> 
>> * Retry DELTA_APPLY_RETRY_COUNT (3) times during delta apply fail before reverting to regular pull [Christina Ying Wang]
>> * Revert to regular pull immediately on delta server failure (code 400s) [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.12.2
>> #### (2025-02-11)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.92 [balena-renovate[bot]]
>> 
>> ### balena-supervisor-16.12.1
>> #### (2025-02-10)
>> 
>> * Pin io-ts version to v2.2.20 [Felipe Lalanne]
>> * Update network-manager to v1 [Felipe Lalanne]
>> * Update balena-request and balena-register-device [Felipe Lalanne]
>> * Update pinejs-client-request to v8 [Felipe Lalanne]
>> * Update chai utility modules [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v6.4.1+rev7
## (2025-03-07)


<details>
<summary> Update balena-yocto-scripts to 2dac8b83fc45756b7ff1327c71b15930281ba2c5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.17
> ### (2025-03-07)
> 
> * Update product-os/review-commit-action action to v0.2.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.16
> ### (2025-03-06)
> 
> * Update aws/aws-cli to v2.24.19 [balena-renovate[bot]]
> 

</details>

# v6.4.1+rev6
## (2025-03-06)

* add signing environment to workflow dispatch [Alex Gonzalez]

# v6.4.1+rev5
## (2025-03-06)


<details>
<summary> Update balena-yocto-scripts to 7fca80265b4273a246413445cd390f7652857bf7 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.15
> ### (2025-03-05)
> 
> * Update aws/aws-cli to v2.24.18 [balena-renovate[bot]]
> 

</details>

# v6.4.1+rev4
## (2025-03-05)

* Provide signing environments to secure boot yocto workflows [Kyle Harding]

# v6.4.1+rev3
## (2025-03-05)

* Update layers/poky to 9c934f60ce05ba23e9ecaa1e5d540b3baae9a540 [balena-renovate[bot]]

# v6.4.1+rev2
## (2025-03-05)


<details>
<summary> Update balena-yocto-scripts to bc16afdc0d32e3e4f94cb2a44ae3610cc8c2fdbb [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.14
> ### (2025-03-04)
> 
> * Update aws/aws-cli to v2.24.17 [balena-renovate[bot]]
> 

</details>

# v6.4.1+rev1
## (2025-03-04)


<details>
<summary> Update balena-yocto-scripts to a0963e8a0a86ba15eff836aa717e3bb6bb897109 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.13
> ### (2025-03-04)
> 
> * Add signing environment to All Jobs context [Kyle Harding]
> 
> ## balena-yocto-scripts-1.31.12
> ### (2025-03-03)
> 
> * Update aws/aws-cli to v2.24.16 [balena-renovate[bot]]
> 

</details>

# v6.4.1
## (2025-03-04)


<details>
<summary> Update layers/meta-balena to c5c44af22a753a6678504d2f1d3c3f23d1405a45 [balena-renovate[bot]] </summary>

> ## meta-balena-6.4.1
> ### (2025-02-28)
> 
> * tests/device-tree: Rework test to not use the sysfs gpio interface [Florin Sarbu]
> 
> ## meta-balena-6.4.0
> ### (2025-02-27)
> 
> * hup: hooks: silence tpm2_flushcontext trap while updating policy [Joseph Kogut]
> * hup: hooks: update passphrase in TPM NVRAM [Joseph Kogut]
> * os-helpers-tpm2: lowercase vars in print_pcr_val_bin [Joseph Kogut]
> * hup: signed-update: store passphrase in TPM [Joseph Kogut]
> * hostapp-update-hooks: use generate_pcr_digests [Joseph Kogut]
> * balena-init-flasher-tpm: use generate_pcr_digests [Joseph Kogut]
> * balena-init-flasher-tpm: write LUKS passphrase to TPM nvram [Joseph Kogut]
> * os-helpers-tpm2: add generate_pcr_digests [Joseph Kogut]
> * os-helpers-tpm2: add tpm_nvram_store_passphrase [Joseph Kogut]
> * os-helpers-tpm2: add size param to hw_gen_passphrase [Joseph Kogut]
> * cryptsetup-efi-tpm: retrieve passphrase from TPM [Joseph Kogut]
> * os-helpers-tpm2: add tpm_nvram_retrieve_passphrase [Joseph Kogut]
> 

</details>

# v6.3.23+rev6
## (2025-03-03)


<details>
<summary> Update balena-yocto-scripts to 33d6b312a06377c8ac14855dd17143f0a91eb99d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.11
> ### (2025-03-03)
> 
> * Update product-os/review-commit-action action to v0.2.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.10
> ### (2025-03-03)
> 
> * Update aws-actions/configure-aws-credentials action to v4.1.0 [balena-renovate[bot]]
> 

</details>

# v6.3.23+rev5
## (2025-03-03)

* Update layers/poky to 47cb7bfa667b6dad7c44ba62b0689ea303a19dce [balena-renovate[bot]]

# v6.3.23+rev4
## (2025-03-03)


<details>
<summary> Update balena-yocto-scripts to db58d6f22e5dcc3808ed86b256cda1fb3f27c0c9 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.9
> ### (2025-03-03)
> 
> * Update aws/aws-cli to v2.24.15 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.8
> ### (2025-03-03)
> 
> * Update balena-io/balena-cli to v20.2.9 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.7
> ### (2025-03-03)
> 
> * Update actions/create-github-app-token action to v1.11.6 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.6
> ### (2025-03-03)
> 
> * Update aws/aws-cli to v2.22.35 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.5
> ### (2025-03-02)
> 
> * Update actions/download-artifact digest to cc20338 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.4
> ### (2025-03-02)
> 
> * Unpack all artifacts for S3 upload [Kyle Harding]
> 
> ## balena-yocto-scripts-1.31.3
> ### (2025-02-28)
> 
> * Rename build environment to signing environment [Kyle Harding]
> * Do not allow changing the S3 deploy environment [Kyle Harding]
> 

</details>

# v6.3.23+rev3
## (2025-02-28)


<details>
<summary> Update balena-yocto-scripts to 30d173e0cc80789ecaf0c11970f8bb4e3f93d486 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.31.2
> ### (2025-02-27)
> 
> * Unset the new environment inputs until they have been deployed [Kyle Harding]
> 
> ## balena-yocto-scripts-1.31.1
> ### (2025-02-27)
> 
> * Update Pin dependencies [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.31.0
> ### (2025-02-27)
> 
> * Remove balena API key from yocto build step [Kyle Harding]
> * Separate build jobs by environments [Kyle Harding]
> 

</details>

# v6.3.23+rev2
## (2025-02-28)

* Update layers/meta-balena-hab to a41f8aaa4c0e0be72ddd888d24ebc2bd347efc77 [balena-renovate[bot]]

# v6.3.23+rev1
## (2025-02-26)


<details>
<summary> Update balena-yocto-scripts to 554a174f504e2e6aa0c51b59b9279efe8e16d8f0 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.36
> ### (2025-02-26)
> 
> * Update product-os/review-commit-action action to v0.1.12 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.35
> ### (2025-02-26)
> 
> * Update balena-os/leviathan action to v2.31.90 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.34
> ### (2025-02-25)
> 
> * Update product-os/review-commit-action action to v0.1.11 [balena-renovate[bot]]
> 

</details>

# v6.3.23
## (2025-02-25)


<details>
<summary> Update layers/meta-balena to 12c56bcfd6d3dbae81fafa8e3eb3641be575e7c0 [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.23
> ### (2025-02-25)
> 
> * modemmanager: patch for Cinterion port types [Kirill Zabelin]
> 

</details>

# v6.3.22+rev1
## (2025-02-25)

* Update layers/poky to 975fa4831521d56a7e782b6cd0140d14a0f41b99 [balena-renovate[bot]]

# v6.3.22
## (2025-02-25)


<details>
<summary> Update layers/meta-balena to 5dfed54ec4ffcfb78d1af5a53a8cb8d7e569a806 [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.22
> ### (2025-02-24)
> 
> * kernel-devsrc.bb: Use recipe from Poky for 6.12+ kernels [Florin Sarbu]
> 
> ## meta-balena-6.3.21
> ### (2025-02-21)
> 
> * kernel-balena.bbclass: Add aufs patches for 6.12 kernels [Florin Sarbu]
> 
> ## meta-balena-6.3.20
> ### (2025-02-18)
> 
> * resin-mounts: only run non-encrypted mount if partition exists [Alex Gonzalez]
> 

</details>

# v6.3.19+rev2
## (2025-02-25)


<details>
<summary> Update balena-yocto-scripts to 2620a0faf744cb9561c6e0b402c913c19b251ff6 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.33
> ### (2025-02-24)
> 
> * Remove legacy yocto NFS cache host setup [Kyle Harding]
> 
> ## balena-yocto-scripts-1.30.32
> ### (2025-02-21)
> 
> * Update actions/upload-artifact action to v4.6.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.31
> ### (2025-02-21)
> 
> * barys: build unique machine-image combinations [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.30.30
> ### (2025-02-17)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.3.19+rev1
## (2025-02-25)

* Update layers/meta-compulab-bsp to 18ad7cc27ad2dc461e5fd2e04ac51c0c9df7354e [balena-renovate[bot]]

# v6.3.19
## (2025-02-15)


<details>
<summary> Update layers/meta-balena to da5f840db1f2dee4e4c5893f31ddf29c0bb9237f [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.19
> ### (2025-02-13)
> 
> * wpa-supplicant: Update to recipe from Kirkstone [Florin Sarbu]
> 
> ## meta-balena-6.3.18
> ### (2025-02-07)
> 
> * Update actions/setup-python digest to 4237552 [balena-renovate[bot]]
> 
> ## meta-balena-6.3.17
> ### (2025-02-07)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to ae96a7e [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.89
>> #### (2025-02-06)
>> 
>> * Update balena-os/leviathan-worker to v2.9.57 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.88
>> #### (2025-02-06)
>> 
>> * Fix running tests over local worker IP [Ryan Cooke]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.3.16
> ### (2025-02-06)
> 
> * tests: os: swap: increase wiggle room in swap check [Ryan Cooke]
> 
> ## meta-balena-6.3.15
> ### (2025-02-06)
> 
> * tests: cloud: env vars: restart supervisor to speed up tests [Ryan Cooke]
> 
> ## meta-balena-6.3.14
> ### (2025-02-05)
> 
> * tests: secureboot: remove preload test for secureboot enabled DUTs [Ryan Cooke]
> 
> ## meta-balena-6.3.13
> ### (2025-02-01)
> 
> * tests: secureboot: fix reference to unavailable kernel-module-headers [Ryan Cooke]
> 

</details>

# v6.3.12+rev5
## (2025-02-15)


<details>
<summary> Update balena-yocto-scripts to 4246a1c0e1440417020de05f51e05941d6a83900 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.29
> ### (2025-02-15)
> 
> * Update actions/create-github-app-token action to v1.11.5 [balena-renovate[bot]]
> 

</details>

# v6.3.12+rev4
## (2025-02-13)

* Update layers/meta-compulab-bsp to 95c7bd9d9fb768bc39ab1ac2735fddb835c5fcbb [balena-renovate[bot]]

# v6.3.12+rev3
## (2025-02-11)


<details>
<summary> Update contracts to 1adfd1c331b3464969cc09a5c7cc3583ef1fe3de [balena-renovate[bot]] </summary>

> ## contracts-2.0.128
> ### (2025-02-05)
> 
> * Improve testing of contracts [Felipe Lalanne]
> * Remove unused sw.os-image contracts [Felipe Lalanne]
> 

</details>

# v6.3.12+rev2
## (2025-02-11)

* Update layers/meta-compulab-bsp to ae4e6022c3f19db7d26364f54b6acc56db9c415f [balena-renovate[bot]]

# v6.3.12+rev1
## (2025-02-11)


<details>
<summary> Update balena-yocto-scripts to aa023bcecf7150e38137b401a6e4043c5ea7815d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.28
> ### (2025-02-11)
> 
> * Update aws-actions/configure-aws-credentials action to v4.1.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.27
> ### (2025-02-06)
> 
> * Update balena-os/leviathan action to v2.31.89 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.26
> ### (2025-02-06)
> 
> * Update actions/create-github-app-token action to v1.11.3 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.25
> ### (2025-02-06)
> 
> * generate-oscontracts: remove sw.os-image selector [Ryan Cooke]
> 
> ## balena-yocto-scripts-1.30.24
> ### (2025-02-03)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.3.12
## (2025-01-31)


<details>
<summary> Update layers/meta-balena to a62daefb9f01eb0c494ec27b1efe051b40f1f54b [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.12
> ### (Invalid date)
> 
> * kernel-balena.bbclass: silence regex escape warnings [Michal Toman]
> * kernel-balena.bbclass: Add aufs patches for 6.6 kernels [Michal Toman]
> 
> ## meta-balena-6.3.11
> ### (2025-01-27)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.12.0 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.12.0
>> #### (2025-01-20)
>> 
>> * Update contrato to v0.12.0 [Felipe Lalanne]
>> * Update alpine base image to 3.21 [Felipe Lalanne]
>> * Update Node support to v22 [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.11.0
>> #### (2025-01-14)
>> 
>> * Add support for `io.balena.update.requires-reboot` [Felipe Lalanne]
>> * Move reboot breadcrumb check to device-state [Felipe Lalanne]
>> * Refactor device-config as part of device-state [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.3.10
> ### (2025-01-27)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 25370da [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.87
>> #### (2025-01-26)
>> 
>> * Update actions/upload-artifact digest to 65c4c4a [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.86
>> #### (2025-01-26)
>> 
>> * Fix extractVersion renovate template [Kyle Harding]
>> 
>> ### leviathan-2.31.85
>> #### (2025-01-24)
>> 
>> * Update core/contracts digest to cde8b88 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.84
>> #### (2025-01-23)
>> 
>> * lib/components: Add partition index for Jetson TX2 NX types [Alexandru Costache]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.3.9
> ### (2025-01-27)
> 
> * workflows: iot-gate-imx8plus: add custom template path [Alexandru Costache]
> 

</details>

# v6.3.8+rev6
## (2025-01-31)


<details>
<summary> Update contracts to b042ab7fbdd2b774e8b462f442c1c37fa6da1377 [balena-renovate[bot]] </summary>

> ## contracts-2.0.127
> ### (2025-01-28)
> 
> * Mark alpine 3.21 as the default alpine version [Thodoris Greasidis]
> 
> ## contracts-2.0.126
> ### (2025-01-28)
> 
> * Add alpine 3.21 [Felipe Lalanne]
> 

</details>

# v6.3.8+rev5
## (2025-01-31)


<details>
<summary> Update balena-yocto-scripts to 0789537c32942ad53f61c59388d71b87a831387d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.23
> ### (2025-02-01)
> 
> * Update actions/create-github-app-token action to v1.11.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.22
> ### (2025-01-28)
> 
> * Update balena-os/leviathan action to v2.31.87 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.21
> ### (2025-01-27)
> 
> * Update aws-actions/configure-aws-credentials action to v4.0.3 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.20
> ### (2025-01-26)
> 
> * Update balena-os/leviathan action to v2.31.86 [balena-renovate[bot]]
> 

</details>

# v6.3.8+rev4
## (2025-01-31)

* Update balena-os/balena-yocto-scripts to 0789537c32942ad53f61c59388d71b87a831387d [balena-renovate[bot]]

# v6.3.8+rev3
## (2025-01-25)

* Update layers/meta-balena-hab to 83c4e925031775d14ff694befb791897840848ba [balena-renovate[bot]]

# v6.3.8+rev2
## (2025-01-25)


<details>
<summary> Update balena-yocto-scripts to 72f8fda1568907e4e8bf0c759a7047f60ee12be6 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.19
> ### (2025-01-24)
> 
> * Update balena-os/leviathan action to v2.31.85 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.18
> ### (2025-01-23)
> 
> * barys: allow to specify custom templates paths directly [Alex Gonzalez]
> * generate-conf-notes: simplify arguments [Alex Gonzalez]
> * barys: do not build duplicated machines [Alex Gonzalez]
> * workflows: yocto-build-deploy: distinguish machine from slug [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.30.17
> ### (2025-01-20)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.3.8+rev1
## (2025-01-25)

* Update layers/meta-freescale-3rdparty to 48516272d97f9415e0ee3ab54a923e4c40143e69 [balena-renovate[bot]]

# v6.3.8
## (2025-01-24)


<details>
<summary> Update layers/meta-balena to 15c5d3177f936cbe7dbe03141d46476cebc57c36 [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.8
> ### (2025-01-22)
> 
> * resin-init-flasher: add openssl dependency [Alex Gonzalez]
> * initrdscript: copy image signature to memory if required [Alex Gonzalez]
> 

</details>

# v6.3.7+rev1
## (2025-01-23)

* make sure emmc boots from partition boot0 [Alex Gonzalez]
* make sure emmc boots from partition boot0 [Alex Gonzalez]
* let the iot-gate-imx8-sb workflow deploy to a specified slug [Alex Gonzalez]

# v6.3.7
## (2025-01-21)


<details>
<summary> Update layers/meta-balena to 015a967f1e4a442bf7211cf9fcf9e8739c5cabf4 [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.7
> ### (2025-01-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 03a7057 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.83
>> #### (2025-01-09)
>> 
>> * Update balena-io/balena-cli to v20.2.1 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.82
>> #### (2025-01-09)
>> 
>> * patch: Add retention & compression to Leviathan action artifacts [Vipul Gupta]
>> 
> 
> </details>
> 
> 

</details>

# v6.3.6
## (2025-01-17)


<details>
<summary> Update layers/meta-balena to a65d804761370a77ce74c65db7a553ec8bfbe8da [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.6
> ### (2025-01-17)
> 
> * images: balena-image*: Set balenaos-img.sig image type for signed builds [Alex Gonzalez]
> * classes: balenaos-img.sig: Rename the sign image type to balenaos-img.sig [Alex Gonzalez]
> * image_types_balena.bbclass: Move image signing code here [Florin Sarbu]
> 
> ## meta-balena-6.3.5
> ### (2025-01-16)
> 
> * classes/kernel-balena: Avoid re-building kernel modules when not signed [Alexandru Costache]
> 
> ## meta-balena-6.3.4
> ### (2025-01-16)
> 
> * workflows: iot-gate-imx8: add custom template path [Alex Gonzalez]
> 

</details>

# v6.3.3
## (2025-01-16)


<details>
<summary> Update layers/meta-balena to d752abb95a6c7b66777d348ccb9076e87e15fbe1 [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.3
> ### (2025-01-15)
> 
> * tests: hup: rollback-altboot: replace while loop over SSH to speed up tests [Ryan Cooke]
> 

</details>

# v6.3.2+rev3
## (2025-01-16)


<details>
<summary> Update contracts to cde8b8829cc36e1b98fe4a93eef5c901fc6e62c2 [balena-renovate[bot]] </summary>

> ## contracts-2.0.125
> ### (2025-01-15)
> 
> * hw.device-type: Switch to using markdown for links [Alexandru Costache]
> 
> ## contracts-2.0.124
> ### (2025-01-07)
> 
> * sw.os+hw.device-type: Add Forecr DSB Orin Nano 8GB and Orin NX 16GB distro tpl files [Alexandru Costache]
> * forecr-dsb-ornx-lan-orin-nx-16gb: Add new public device type [Alexandru Costache]
> 
> ## contracts-2.0.123
> ### (2025-01-02)
> 
> * Forecr DSB ORNX: Update device name [Alexandru]
> 

</details>

# v6.3.2+rev2
## (2025-01-16)

* Update balena-os/balena-yocto-scripts to f5ec6993fd683b9a933bda067594ae5de6208fbd [balena-renovate[bot]]

# v6.3.2+rev1
## (2025-01-15)

* add custom template path to iot-gate-imx8 [Alex Gonzalez]
* add IOT Gate i.MX8 secure boot variant [Alex Gonzalez]
* add HAB support [Alex Gonzalez]

# v6.3.2
## (2025-01-15)


<details>
<summary> Update layers/meta-balena to 89e024a74dce245954d881fa5555855b79319941 [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.2
> ### (2025-01-14)
> 
> * tests: secureboot: imx: refactor bootloader config integrity tests [Alex Gonzalez]
> * tests: secureboot: imx: refactor bootloader integrity test [Alex Gonzalez]
> * tests: secureboot: imx: support compressed files pattern replacement [Alex Gonzalez]
> * tests: secureboot: fix function that confirms a failed boot [Alex Gonzalez]
> 

</details>

# v6.3.1
## (2025-01-14)


<details>
<summary> Update layers/meta-balena to 59f6652dcaa645cbd629ed1199d1de956d2deab0 [balena-renovate[bot]] </summary>

> ## meta-balena-6.3.1
> ### (2025-01-13)
> 
> * peak: Update to version 8.19.0 [Florin Sarbu]
> 
> ## meta-balena-6.3.0
> ### (2025-01-09)
> 
> * Update usb-modeswitch to version 2.6.1 [Florin Sarbu]
> 

</details>

# v6.2.8+rev2
## (2025-01-14)


<details>
<summary> Update balena-yocto-scripts to f5ec6993fd683b9a933bda067594ae5de6208fbd [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.16
> ### (2025-01-13)
> 
> * workflows: yocto-build-deploy: allow to pass barys arguments [Alex Gonzalez]
> * barys: allow for custom templates [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.30.15
> ### (2025-01-13)
> 
> * revert to building secure boot with cache [Alex Gonzalez]
> * workflows: yocto-build-deploy: allow to override SIGN_GRUB_KEY_ID [Alex Gonzalez]
> * workflows: yocto-build-deploy: add PKI signing key ID [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.30.14
> ### (2025-01-10)
> 
> * Update actions/upload-artifact action to v4.6.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.13
> ### (2025-01-10)
> 
> * workflows: yocto-build-deploy: add SSH key to environment [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.30.12
> ### (2025-01-09)
> 
> * Update balena-os/leviathan action to v2.31.83 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.11
> ### (2025-01-09)
> 
> * Update balena-os/leviathan action to v2.31.82 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.10
> ### (2025-01-09)
> 
> * Update tespkg/actions-cache action to v1.7.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.9
> ### (2025-01-09)
> 
> * Update balena-os/leviathan action to v2.31.81 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.8
> ### (2025-01-09)
> 
> * Upload yocto build logs even on failure [Kyle Harding]
> 

</details>

# v6.2.8+rev1
## (2025-01-10)

* Update layers/meta-openembedded to 66ec16850573a7ec69248b81f9904cdfba79b930 [balena-renovate[bot]]

# v6.2.8
## (2025-01-08)


<details>
<summary> Update layers/meta-balena to 2043b093aced21ed2caf1649d38e34e282361dda [balena-renovate[bot]] </summary>

> ## meta-balena-6.2.8
> ### (2025-01-08)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 6652ce0 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.81
>> #### (2025-01-07)
>> 
>> * Update core/contracts digest to b7d2bb8 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.80
>> #### (2025-01-06)
>> 
>> * Update core/contracts digest to 44bbd40 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.79
>> #### (2025-01-06)
>> 
>> * Update balena-io/balena-cli to v20.1.6 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.78
>> #### (2025-01-06)
>> 
>> * core: ssh tunnels: fix auth errors when worker is in prod mode [rcooke-warwick]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.2.7
> ### (2025-01-08)
> 
> * balena-image-flasher: depend on balena-image:do_image_complete [Michal Toman]
> 

</details>

# v6.2.6
## (2025-01-07)


<details>
<summary> Update layers/meta-balena to 6917dadbeaae7d949db55eac399b84c27a7e8035 [balena-renovate[bot]] </summary>

> ## meta-balena-6.2.6
> ### (2025-01-03)
> 
> * workflows/meta-balena-esr: fix version array bash [Ryan Cooke]
> 
> ## meta-balena-6.2.5
> ### (Invalid date)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c4feff6 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.77
>> #### (Invalid date)
>> 
>> * Update core/contracts digest to 8bd5651 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.2.4+rev2
## (2025-01-07)


<details>
<summary> Update balena-yocto-scripts to 8d8a26d86da4a0b87f71d27f9b4504023491063e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.7
> ### (2025-01-06)
> 
> * Update balena-os/leviathan action to v2.31.79 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.6
> ### (2025-01-06)
> 
> * Update balena-os/leviathan action to v2.31.78 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.5
> ### (2025-01-06)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.4
> ### (Invalid date)
> 
> * Update actions/create-github-app-token action to v1.11.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.3
> ### (Invalid date)
> 
> * Update balena-os/leviathan action to v2.31.77 [balena-renovate[bot]]
> 

</details>

# v6.2.4+rev1
## (2024-12-27)


<details>
<summary> Update contracts to 8bd56512c375e2f39b532fdb3882a7b5243f7ece [balena-renovate[bot]] </summary>

> ## contracts-2.0.122
> ### (2024-12-23)
> 
> * hw.device-type: add Forecr DSB ORNX entries [Alex Suykov]
> 

</details>

# v6.2.4
## (2024-12-27)


<details>
<summary> Update layers/meta-balena to 88eebcdae6187f606db9c9c3bd6c9542ba4a9bec [balena-renovate[bot]] </summary>

> ## meta-balena-6.2.4
> ### (2024-12-26)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.10.3 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.10.3
>> #### (2024-12-20)
>> 
>> * Update systeminformation to v5.23.8 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-16.10.2
>> #### (2024-12-18)
>> 
>> * Wait for service dependencies to be running [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.2.3
> ### (2024-12-21)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 2a609bc [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.76
>> #### (2024-12-19)
>> 
>> * lib/components/os: Add SRD3 JP4 and JP5 device type boot partition indexes [Alexandru Costache]
>> 
>> ### leviathan-2.31.75
>> #### (2024-12-19)
>> 
>> * Update balena-io/balena-cli to v20.1.2 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.74
>> #### (2024-12-19)
>> 
>> * Update docker/setup-buildx-action digest to 6524bf6 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.73
>> #### (2024-12-18)
>> 
>> * Update core/contracts digest to 9383b36 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.72
>> #### (2024-12-18)
>> 
>> * Update actions/upload-artifact digest to 6f51ac0 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.71
>> #### (2024-12-17)
>> 
>> * Enable selection of workers with locked DUT in secureboot tests [Ryan Cooke]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.2.2
> ### (2024-12-20)
> 
> * hostapp-update-hooks: fix path for grub_extraenv in blacklist [Alex Gonzalez]
> 

</details>

# v6.2.1+rev5
## (2024-12-27)

* Update layers/poky to db0505b9ba33015038eaecce835fd991db32ed20 [balena-renovate[bot]]

# v6.2.1+rev4
## (2024-12-21)

* Update layers/poky to be48ef3d1bab50824c6678748bcfa897a2a6ca8a [balena-renovate[bot]]

# v6.2.1+rev3
## (2024-12-20)

* Update layers/poky to ce1fa3eec036c866e1c0fb091057349f203ea6a2 [balena-renovate[bot]]

# v6.2.1+rev2
## (2024-12-20)


<details>
<summary> Update balena-yocto-scripts to eaab5a2fccab6406d5f75a11d9a0575fd675c197 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.30.2
> ### (2024-12-20)
> 
> * Update actions/upload-artifact action to v4.5.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.1
> ### (2024-12-19)
> 
> * Update balena-os/leviathan action to v2.31.76 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.30.0
> ### (2024-12-19)
> 
> * Append to MIRRORS instead of PREMIRRORS to limit egress [Kyle Harding]
> * Use dedicated AWS S3 buckets for download mirrors [Kyle Harding]
> 

</details>

# v6.2.1+rev1
## (2024-12-19)


<details>
<summary> Update balena-yocto-scripts to 8ac2c94cba482a68902453f71b758d2fc3907f98 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.29.10
> ### (2024-12-19)
> 
> * Update balena-os/leviathan action to v2.31.75 [balena-renovate[bot]]
> 

</details>

# v6.2.1
## (2024-12-19)


<details>
<summary> Update layers/meta-balena to aa715d098183a09e3f52467f5118f51646c796f6 [balena-renovate[bot]] </summary>

> ## meta-balena-6.2.1
> ### (2024-12-19)
> 
> * classes: kernel-balena: configure reset on oops [Alex Gonzalez]
> 

</details>

# v6.2.0+rev5
## (2024-12-19)


<details>
<summary> Update contracts to 9383b369225a93451dcb595930106a36f5b2dc45 [balena-renovate[bot]] </summary>

> ## contracts-2.0.121
> ### (2024-12-18)
> 
> * hw.device-type: Fix compatibility with existing sdk structure [Alexandru Costache]
> 
> ## contracts-2.0.120
> ### (2024-12-18)
> 
> * add eg5120-imx8mp contract [Ryan Cooke]
> 

</details>

# v6.2.0+rev4
## (2024-12-19)


<details>
<summary> Update balena-yocto-scripts to 38faafe38bac71797e5ae6667e07082e4e4f1d67 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.29.9
> ### (2024-12-19)
> 
> * Update balena-os/leviathan action to v2.31.73 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.29.8
> ### (2024-12-18)
> 
> * Update balena-os/leviathan action to v2.31.72 [balena-renovate[bot]]
> 

</details>

# v6.2.0+rev3
## (2024-12-18)

* Update layers/meta-compulab-bsp to e1e797d71410d517830f943ad8cacc38e2703e8b [balena-renovate[bot]]

# v6.2.0+rev2
## (2024-12-18)


<details>
<summary> Update contracts to 9ce0ad766c4f9b46cd78462813ff01600a61cde5 [balena-renovate[bot]] </summary>

> ## contracts-2.0.119
> ### (2024-12-16)
> 
> * contracts/hw.device-type: Update instructions for Orin flasher types [Alexandru Costache]
> 
> ## contracts-2.0.118
> ### (2024-12-04)
> 
> * hw.device-type: update logo for nitrogen8M Mini [Jonathan Berger]
> 

</details>

# v6.2.0+rev1
## (2024-12-18)


<details>
<summary> Update balena-yocto-scripts to 1c15d4194787879aeec7a84c22bf3dd2712f239a [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.29.7
> ### (2024-12-17)
> 
> * Unset AWS credentials to avoid overriding MinIO credentials [Kyle Harding]
> 
> ## balena-yocto-scripts-1.29.6
> ### (2024-12-17)
> 
> * Update balena-os/leviathan action to v2.31.71 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.29.5
> ### (2024-12-16)
> 
> * Remove hostapp creation step [Ryan Cooke]
> 

</details>

# v6.2.0
## (2024-12-16)


<details>
<summary> Update layers/meta-balena to 3033e1adebd2ec79f9528e83d616ccf27bee4035 [balena-renovate[bot]] </summary>

> ## meta-balena-6.2.0
> ### (2024-12-16)
> 
> * resin-init-flasher: with secure boot, authenticate the inner image [Michal Toman]
> 

</details>

# v6.1.27
## (2024-12-15)


<details>
<summary> Update layers/meta-balena to 000eb51f9196fe15bbefa8c4ae7639639ccc8e48 [balena-renovate[bot]] </summary>

> ## meta-balena-6.1.27
> ### (2024-12-14)
> 
> * README: Add fan profile and power mode info to docs [Alexandru Costache]
> 

</details>

# v6.1.26+rev1
## (2024-12-15)

* Update layers/meta-compulab to 0202f9768498eadc36e9f09bbde03b68266c4505 [balena-renovate[bot]]

# v6.1.26
## (2024-12-14)


<details>
<summary> Update layers/meta-balena to 5523e50b280d0182421b7d39392a61c253f00b79 [balena-renovate[bot]] </summary>

> ## meta-balena-6.1.26
> ### (2024-12-12)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to f308947 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.70
>> #### (2024-12-12)
>> 
>> * Update balena-io/balena-cli to v20.1.0 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.1.25
> ### (2024-12-11)
> 
> * github/workflows: Add yocto label to runs_on [Alexandru Costache]
> 
> <details>
> <summary> Update tests/leviathan digest to 3a37005 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.69
>> #### (2024-12-10)
>> 
>> * os/balenaos: Update Xavier and Xavier NX boot partitions for JP5 [Alexandru]
>> 
>> ### leviathan-2.31.68
>> #### (2024-12-07)
>> 
>> * Update balena-io/balena-cli to v20.0.9 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.67
>> #### (2024-12-06)
>> 
>> * Make leviathan worker ref configurable via env var [Ryan Cooke]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.1.24
> ### (2024-12-11)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.10.1 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.10.1
>> #### (2024-12-11)
>> 
>> * Specify `/tmp/balena|resin` directories as necessary [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.10.0
>> #### (2024-12-10)
>> 
>> * Add PowerFanConfig config backend [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.1.23
> ### (2024-12-06)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.9.0 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.9.0
>> #### (2024-12-06)
>> 
>> * Add ability to stream logs from host services to cloud [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.8.0
>> #### (2024-12-05)
>> 
>> * Take update locks for host-config changes [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.7.8
>> #### (2024-11-28)
>> 
>> * Clean up remaining locks on state settle [Felipe Lalanne]
>> * Refactor update-locks implementation [Felipe Lalanne]
>> * Refactor lockfile module [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.1.22
> ### (2024-12-05)
> 
> * os-helpers-fs: add function to erase disks [Alex Gonzalez]
> 

</details>

# v6.1.21+rev4
## (2024-12-14)


<details>
<summary> Update balena-yocto-scripts to 47f64ca1617288a0e4da6af73609155981865712 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.29.4
> ### (2024-12-14)
> 
> * Compress artifacts with gzip and zstd before encrypting [Kyle Harding]
> 
> ## balena-yocto-scripts-1.29.3
> ### (2024-12-13)
> 
> * Update Pin dependencies [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.29.2
> ### (2024-12-13)
> 
> * Update balena-os/leviathan action to v2.31.70 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.29.1
> ### (2024-12-13)
> 
> * re-enable AMI deploys [Ryan Cooke]
> 
> ## balena-yocto-scripts-1.29.0
> ### (2024-12-13)
> 
> * Use S3 sstate cache on self-hosted runners [Kyle Harding]
> * Sync shared downloads to S3 to use as a sources mirror [Kyle Harding]
> * Sync the shared sstate to github actions cache [Kyle Harding]
> * Use legacy yocto NFS cache as a source mirror [Kyle Harding]
> * Enable mirror tarballs bitbake feature [Kyle Harding]
> 
> ## balena-yocto-scripts-1.28.1
> ### (2024-12-10)
> 
> * Update balena-os/leviathan action to v2.31.69 [balena-renovate[bot]]
> 

</details>

# v6.1.21+rev3
## (2024-12-09)


<details>
<summary> Update balena-yocto-scripts to 4b3036aab57f3a204049d79f38fc013302f66c12 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.28.0
> ### (2024-12-09)
> 
> * Update the App Id and Private Key for ephemeral app tokens [Kyle Harding]
> 
> ## balena-yocto-scripts-1.27.20
> ### (2024-12-09)
> 
> * barys: add support for scarthgap [Joseph Kogut]
> * barys: make honister+ syntax default [Joseph Kogut]
> 

</details>

# v6.1.21+rev2
## (2024-12-07)


<details>
<summary> Update balena-yocto-scripts to cece7bfab266136d81db610c3b22dae221ee7682 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.27.19
> ### (2024-12-07)
> 
> * Update balena-os/leviathan action to v2.31.68 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.18
> ### (2024-12-07)
> 
> * Update balena-os/leviathan action to v2.31.67 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.17
> ### (2024-12-04)
> 
> * Update balena-os/leviathan action to v2.31.66 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.16
> ### (2024-11-29)
> 
> * Set additional github token permissions [Ryan Cooke]
> 
> ## balena-yocto-scripts-1.27.15
> ### (2024-11-23)
> 
> * Update balena-os/leviathan action to v2.31.65 [balena-renovate[bot]]
> 

</details>

# v6.1.21+rev1
## (2024-12-06)

* customize shutdown on initramfs [Alex Gonzalez]
* customize shutdown [Alex Gonzalez]

# v6.1.21
## (2024-12-05)


<details>
<summary> Update layers/meta-balena to e6d699bfffea71667b9551a93f6ee40f56a8ad79 [balena-renovate[bot]] </summary>

> ## meta-balena-6.1.21
> ### (2024-12-04)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 90d1685 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.66
>> #### (2024-12-04)
>> 
>> * Update core/contracts digest to 474ab2d [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.1.20
> ### (2024-12-04)
> 
> * kernel-module-build: update to 3.0.1 [Alex Gonzalez]
> * tests: secureboot: fix passing of kernel headers version [Alex Gonzalez]
> * tests: secureboot: add dm devices support in FDE test [Alex Gonzalez]
> * tests: secureboot: add imx specialization [Alex Gonzalez]
> 
> ## meta-balena-6.1.19
> ### (2024-12-03)
> 
> * balena-image-initramfs: add zram module [Alex Gonzalez]
> * initrdscripts: add zram module [Alex Gonzalez]
> * resin-init-flasher: search /tmp explicitly [Joseph Kogut]
> * kernel-balena: enable CRYPTO_ZSTD for zram [Joseph Kogut]
> 
> ## meta-balena-6.1.18
> ### (2024-12-03)
> 
> * Explicitly set GITHUB_TOKEN permissions for yocto workflow [Ryan Cooke]
> 
> ## meta-balena-6.1.17
> ### (2024-12-02)
> 
> * resin-init-flasher: adapt EFI snippets to non-LUKS devices support [Alex Gonzalez]
> * balena-config-vars: adapt to flasher non-LUKS device support [Alex Gonzalez]
> * resin-init-flasher: add default LUKS configuration [Alex Gonzalez]
> * hostapp-update-hooks: replace the identification of encrypted partitions [Alex Gonzalez]
> 
> ## meta-balena-6.1.16
> ### (2024-11-27)
> 
> * classes/kernel-balena: Add aufs patches for 6.1 kernels [Florin Sarbu]
> 
> ## meta-balena-6.1.15
> ### (2024-11-26)
> 
> * initrdscripts/migrate: Allow overriding of target internal devices [Alexandru Costache]
> 
> ## meta-balena-6.1.14
> ### (2024-11-23)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 64ba6a3 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.65
>> #### (2024-11-23)
>> 
>> * Update balena-os/leviathan-worker to v2.9.50 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.64
>> #### (2024-11-23)
>> 
>> * Update core/contracts digest to 88fb8ad [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.63
>> #### (2024-11-23)
>> 
>> * Update balena-io/balena-cli to v20 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.1.13+rev4
## (2024-12-03)

* Explicitly set GITHUB_TOKEN permissions for yocto workflow [Ryan Cooke]

# v6.1.13+rev3
## (2024-11-28)

* Update layers/meta-compulab-bsp to 3e7050b60551f0d4d9505e1e5f202ad548a7a7a4 [balena-renovate[bot]]

# v6.1.13+rev2
## (2024-11-25)


<details>
<summary> Update contracts to 01757392e1088465b996fb9e92e1b6ab8a45d3b1 [balena-renovate[bot]] </summary>

> ## contracts-2.0.117
> ### (2024-11-25)
> 
> * hw.device-type: Rename Seeed J3010 and J4012 to include module name [Alexandru Costache]
> 

</details>

# v6.1.13+rev1
## (2024-11-22)


<details>
<summary> Update balena-yocto-scripts to f170ea86c0476f46e0144528bcc1387c9da07e11 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.27.14
> ### (2024-11-20)
> 
> * Update balena-os/leviathan action to v2.31.62 [balena-renovate[bot]]
> 

</details>

# v6.1.13
## (2024-11-22)


<details>
<summary> Update layers/meta-balena to 7db3c31ccc6640f4c424e910db6999e06d27f34d [balena-renovate[bot]] </summary>

> ## meta-balena-6.1.13
> ### (2024-11-22)
> 
> * u-boot: env_resin: fix use of skip bootcount [Alex Gonzalez]
> * initrdscripts: migrate: panic on installation failure [Alex Gonzalez]
> 
> ## meta-balena-6.1.12
> ### (2024-11-21)
> 
> * balena-os: allow to specify early console for OS development builds [Alex Gonzalez]
> 
> ## meta-balena-6.1.11
> ### (2024-11-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to ae505eb [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.62
>> #### (2024-11-20)
>> 
>> * Update actions/checkout digest to 11bd719 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.61
>> #### (2024-11-20)
>> 
>> * Update balena-io/balena-cli to v19.16.0 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.1.10+rev4
## (2024-11-20)

* Update layers/meta-compulab-bsp to 3a9724ca2f7d3a55cef3a648b814c5b26bd18c86 [balena-renovate[bot]]

# v6.1.10+rev3
## (2024-11-19)


<details>
<summary> Update balena-yocto-scripts to 55e707dc405e13428fa3abdf594c2828ad0053b0 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.27.13
> ### (2024-11-18)
> 
> * Explicitly set GH_TOKEN permissions [Anton Belodedenko]
> 
> ## balena-yocto-scripts-1.27.12
> ### (2024-11-18)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.11
> ### (2024-11-17)
> 
> * github/workflows/yocto-build-deploy.yml: Add hostapp metadata to OS release [Florin Sarbu]
> 

</details>

# v6.1.10+rev2
## (2024-11-19)

* Update balena-os/balena-yocto-scripts to v1.27.13 [balena-renovate[bot]]

# v6.1.10+rev1
## (2024-11-19)

* Update layers/meta-compulab to a9ef2a47c3ca56f985174b6781882db457bd389f [balena-renovate[bot]]

# v6.1.10
## (2024-11-17)


<details>
<summary> Update layers/meta-balena to 9060838858c8461f42f88c344c8f63ab50c7707b [balena-renovate[bot]] </summary>

> ## meta-balena-6.1.10
> ### (2024-11-15)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.7.7 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.7.7
>> #### (2024-11-11)
>> 
>> * Firewall: allow DNS requests from custom Docker bridge networks [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.1.9
> ### (2024-11-15)
> 
> * Update actions/setup-python digest to 0b93645 [balena-renovate[bot]]
> 
> ## meta-balena-6.1.8
> ### (2024-11-15)
> 
> * recipes-kernel/linux-firmware: Package Intel AX210 firmware [Alexandru Costache]
> 
> ## meta-balena-6.1.7
> ### (2024-11-13)
> 
> * Update actions/checkout digest to 11bd719 [balena-renovate[bot]]
> 
> ## meta-balena-6.1.6
> ### (2024-11-13)
> 
> * Update balena-os/balena-yocto-scripts action to v1.27.10 [balena-renovate[bot]]
> 
> ## meta-balena-6.1.5
> ### (2024-11-13)
> 
> * recipes-support/os-fan-profile: Don't print logs unless configured [Alexandru Costache]
> * Update tests/leviathan digest to 8234f44 [balena-renovate[bot]]
> 
> ## meta-balena-6.1.4
> ### (2024-11-12)
> 
> * os: test for rootfs by-state link uniqueness [Joseph Kogut]
> * common: fix udev helper by-state link creation [Joseph Kogut]
> 
> ## meta-balena-6.1.3
> ### (2024-11-11)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.7.6 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.7.6
>> #### (2024-11-07)
>> 
>> * Update firewall documentation [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.7.5
>> #### (2024-11-07)
>> 
>> * Delete apps not in target from db by appUuid instead of appId [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.7.4
>> #### (2024-10-28)
>> 
>> * Update express to v4.20.0 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-16.7.3
>> #### (2024-10-28)
>> 
>> * Add NXP support to balenaOS secure boot [Alex Gonzalez]
>> 
>> ### balena-supervisor-16.7.2
>> #### (2024-10-18)
>> 
>> * Use bookworm image to source journalctl binaries [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.7.1
>> #### (2024-09-26)
>> 
>> * Add support for init field from compose [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.7.0
>> #### (2024-09-02)
>> 
>> * Store rejected apps in the database [Felipe Lalanne]
>> * Set the app update status when reporting state [Felipe Lalanne]
>> * Add update status to types [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.1.2
> ### (2024-11-11)
> 
> * modemmanager: Update outdated context of patches [Florin Sarbu]
> 
> ## meta-balena-6.1.1
> ### (2024-11-07)
> 
> * README: format the supported Yocto versions for legibility [Alex Gonzalez]
> * Extend README to add balena bootloader [Alex Gonzalez]
> 
> ## meta-balena-6.1.0
> ### (2024-11-01)
> 
> * Add auth. header to /os/v1/config requests [Anton Belodedenko]
> 

</details>

# v6.0.50+rev6
## (2024-11-16)


<details>
<summary> Update balena-yocto-scripts to 2543e49b79e8161d5d2d9f4625ac70101594cd76 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.27.10
> ### (2024-11-11)
> 
> * Set explicit permissions at the job level [Kyle Harding]
> 
> ## balena-yocto-scripts-1.27.9
> ### (2024-11-11)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.8
> ### (2024-11-04)
> 
> * Update product-os/review-commit-action action to v0.1.7 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.7
> ### (2024-11-04)
> 
> * Update Pin product-os/review-commit-action action to 81db18c [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.6
> ### (2024-11-04)
> 
> * Use official aws cli binaries and commands [Kyle Harding]
> 
> ## balena-yocto-scripts-1.27.5
> ### (2024-11-04)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.4
> ### (2024-11-01)
> 
> * Update actions/checkout action to v4.2.2 [balena-renovate[bot]]
> 

</details>

# v6.0.50+rev5
## (2024-11-16)

* Update balena-os/balena-yocto-scripts to v1.27.10 [balena-renovate[bot]]

# v6.0.50+rev4
## (2024-11-16)

* Update layers/poky to 8e092852b63e998d990b8f8e1aa91297dec4430f [balena-renovate[bot]]

# v6.0.50+rev3
## (2024-10-30)

* Update balena-os/balena-yocto-scripts to v1.27.3 [balena-renovate[bot]]

# v6.0.50+rev2
## (2024-10-30)


<details>
<summary> Update balena-yocto-scripts to 9ae5d6075069f8e5dec053701e2a1c6173bf78d7 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.27.3
> ### (2024-10-29)
> 
> * Add pull request write permissions for workflow approvals [Kyle Harding]
> 

</details>

# v6.0.50+rev1
## (2024-10-30)

* fix imx-boot not to use remove on the install task [Alex Gonzalez]

# v6.0.50
## (2024-10-28)


<details>
<summary> Update layers/meta-balena to bbfe78062182eaacc9a524383144a24b731a7372 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.50
> ### (2024-10-26)
> 
> * tests: secureboot: add test to ensure partition integrity [Joseph Kogut]
> 

</details>

# v6.0.49+rev1
## (2024-10-26)

* Update balena-os/balena-yocto-scripts to v1.27.2 [balena-renovate[bot]]

# v6.0.49
## (2024-10-26)


<details>
<summary> Update layers/meta-balena to 1f8d8cd8886b4e78762eb491eb5b00be6400ad4d [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.49
> ### (2024-10-25)
> 
> * tests/os: Add Jetson Orin device-specific fan and power mode smoke tests [Alexandru Costache]
> 
> ## meta-balena-6.0.48
> ### (2024-10-24)
> 
> * os-helpers-fs: introduce a script to split boot partitions [Alex Gonzalez]
> * os-helpers-fs: add a shared script to deploy non-encrypted boot file [Alex Gonzalez]
> * systemd: disable systemd-gpt-generator [Alex Gonzalez]
> * resin-mounts: generalize non-enc boot partition mounter [Alex Gonzalez]
> * classes: kernel-balena: do not remove whole build directory [Alex Gonzalez]
> * efitools: Fix syntax [Alex Gonzalez]
> 

</details>

# v6.0.47+rev3
## (2024-10-25)


<details>
<summary> Update balena-yocto-scripts to ded533f1b8c8ff983dbcff2d219851130f8bfc4d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.27.2
> ### (2024-10-23)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.27.1
> ### (2024-10-23)
> 
> * remove CLI check if not deploying [rcooke-warwick]
> 
> ## balena-yocto-scripts-1.27.0
> ### (2024-10-23)
> 
> * add review-commit-action to wait for approvals on PRT events [Ryan Cooke]
> 

</details>

# v6.0.47+rev2
## (2024-10-25)

* Update layers/meta-openembedded to 4ad41baed6236d499804cbfc4f174042d84fce97 [balena-renovate[bot]]

# v6.0.47+rev1
## (2024-10-25)

* allow abroot to detect an unbootable rollback and fix it up [Alex Gonzalez]
* add conv support to busybox dd for more reliable writes [Alex Gonzalez]
* configure balena bootloader boot in u-boot [Alex Gonzalez]
* increase default environment size for cl-imx8m-mini [Alex Gonzalez]
* use balena bootloader in update hooks [Alex Gonzalez]
* modify u-boot boot command to fetch balena bootloader [Alex Gonzalez]
* deploy balena bootloader in images [Alex Gonzalez]
* fix kexec authentication in balena bootloader [Alex Gonzalez]
* configure linux-compulab with EFI support [Alex Gonzalez]
* add balena bootloader recipe [Alex Gonzalez]

# v6.0.47
## (2024-10-22)


<details>
<summary> Update layers/meta-balena to d6ed535df8dc0cf2b928a7f2f908568702ecb2f2 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.47
> ### (2024-10-21)
> 
> * hostapp-update-hooks: remove alternative bootloader environment files [Alex Gonzalez]
> 

</details>

# v6.0.46+rev4
## (2024-10-21)

* increase linux-compulab local version to 3.2.2.1 [Alex Gonzalez]
* fix kexec freeze by enabling ocotp clocks [Alex Gonzalez]

# v6.0.46+rev3
## (2024-10-20)


<details>
<summary> Update contracts to 88fb8adfa09a1a270d9cd5d59627255298e1684e [balena-renovate[bot]] </summary>

> ## contracts-2.0.116
> ### (2024-10-17)
> 
> * Add alpine 3.20 [Otavio Jacobi]
> 
> ## contracts-2.0.115
> ### (2024-10-17)
> 
> * Add alpine 3.19 [Otavio Jacobi]
> 
> ## contracts-2.0.114
> ### (2024-10-09)
> 
> * sw.os+hw.device-type: Update all Orin devices to r36.3 in sources.list [Alexandru Costache]
> * hw.device-type: Remove superfluous instructions for beagleplay [Alexandru]
> 

</details>

# v6.0.46+rev2
## (2024-10-20)


<details>
<summary> Update balena-yocto-scripts to d9a810c7eb0d8e37c37b1bc27ecc0b4347a9dc21 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.26.0
> ### (2024-10-15)
> 
> * Expose secure boot testing features via matrix input [Kyle Harding]
> 
> ## balena-yocto-scripts-1.25.63
> ### (2024-10-11)
> 
> * Update balena-os/leviathan action to v2.31.60 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.62
> ### (2024-10-11)
> 
> * Fix concurrency and cancel in progress contexts [Kyle Harding]
> 

</details>

# v6.0.46+rev1
## (2024-10-20)

* Update balena-os/balena-yocto-scripts to v1.26.0 [balena-renovate[bot]]

# v6.0.46
## (2024-10-19)


<details>
<summary> Update layers/meta-balena to 95f1922c199e99e1cfaddceee5392e16e14ee018 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.46
> ### (2024-10-19)
> 
> * balena-units-conf: Add os-fan-profile to units conf [Alexandru Costache]
> 
> ## meta-balena-6.0.45
> ### (2024-10-18)
> 
> * workflows/meta-balena-esr: fix version creation bash [Ryan Cooke]
> 
> ## meta-balena-6.0.44
> ### (2024-10-10)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to cf58b57 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.59
>> #### (2024-10-10)
>> 
>> * add secureboot identifier into report name [Ryan Cooke]
>> 
>> ### leviathan-2.31.58
>> #### (2024-10-10)
>> 
>> * Update core/contracts digest to 5ac053b [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.57
>> #### (2024-10-10)
>> 
>> * Update actions/upload-artifact digest to b4b15b8 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.56
>> #### (2024-10-09)
>> 
>> * compose: map qemu volume into worker [Joseph Kogut]
>> 
>> ### leviathan-2.31.55
>> #### (2024-10-08)
>> 
>> * Update actions/upload-artifact digest to 8448086 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.54
>> #### (2024-10-08)
>> 
>> * Update balena-io/balena-cli to v19.0.18 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.53
>> #### (2024-10-08)
>> 
>> * Update actions/checkout digest to eef6144 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.52
>> #### (2024-10-08)
>> 
>> * Update balena-io/balena-cli to v19.0.17 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.51
>> #### (2024-10-07)
>> 
>> * Update actions/upload-artifact digest to 604373d [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.0.43+rev2
## (2024-10-13)

* Update layers/poky to 7e87dc422d972e0dc98372318fcdc63a76347d16 [balena-renovate[bot]]

# v6.0.43+rev1
## (2024-10-11)


<details>
<summary> Update balena-yocto-scripts to b5db1b7f9267c3dcbe515e2841747ef3a0409278 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.61
> ### (2024-10-10)
> 
> * Update balena-os/leviathan action to v2.31.59 [balena-renovate[bot]]
> 

</details>

# v6.0.43
## (2024-10-10)


<details>
<summary> Update layers/meta-balena to ec5d469cfb7954bb684e764dfcd6aa004a818f66 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.43
> ### (2024-10-10)
> 
> * initrdscripts: Wait for boot partition in the abroot script [Michal Toman]
> 
> ## meta-balena-6.0.42
> ### (2024-10-09)
> 
> * flasher: improve logging with secure boot [Joseph Kogut]
> 

</details>

# v6.0.41+rev1
## (2024-10-10)


<details>
<summary> Update balena-yocto-scripts to c7cd7caf5df89090152aee8462dcc82287f70537 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.60
> ### (2024-10-09)
> 
> * Update actions/upload-artifact action to v4.4.3 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.59
> ### (2024-10-09)
> 
> * Update actions/upload-artifact action to v4.4.2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.58
> ### (2024-10-09)
> 
> * Update balena-os/leviathan action to v2.31.56 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.57
> ### (2024-10-08)
> 
> * Update balena-os/leviathan action to v2.31.54 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.56
> ### (2024-10-07)
> 
> * Update actions/upload-artifact action to v4.4.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.55
> ### (2024-10-07)
> 
> * Update balena-os/leviathan action to v2.31.51 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.54
> ### (2024-10-07)
> 
> * Update actions/checkout action to v4.2.1 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.53
> ### (2024-10-07)
> 
> * fix balena deploy quotes [Ryan Cooke]
> 

</details>

# v6.0.41
## (2024-10-09)


<details>
<summary> Update layers/meta-balena to 1fcd66fe37f5d683c57d9187f3f819f139ff1baf [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.41
> ### (2024-10-09)
> 
> * Update balena-os/balena-yocto-scripts action to v1.25.59 [balena-renovate[bot]]
> 
> ## meta-balena-6.0.40
> ### (2024-10-08)
> 
> * os-helpers-efi: silence secure boot variable checks [Joseph Kogut]
> * os-helpers-efi: silence od stderr [Joseph Kogut]
> 
> ## meta-balena-6.0.39
> ### (2024-10-07)
> 
> * tests: hup: login with sdk before fetching image [Ryan Cooke]
> 

</details>

# v6.0.38+rev3
## (2024-10-09)

* Update balena-os/balena-yocto-scripts to v1.25.57 [balena-renovate[bot]]

# v6.0.38+rev2
## (2024-10-07)

* Update balena-os/balena-yocto-scripts to v1.25.52 [balena-renovate[bot]]

# v6.0.38+rev1
## (2024-10-07)


<details>
<summary> Update balena-yocto-scripts to a9654d395259d264d463c80d62bf53231776a0a1 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.52
> ### (2024-10-07)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.0.38
## (2024-10-05)


<details>
<summary> Update layers/meta-balena to e07b03c3d59770c73ed3c32bbcbc1046ce4438b6 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.38
> ### (2024-10-04)
> 
> * tpm2: ensure auth session contexts are flushed after use [Joseph Kogut]
> 

</details>

# v6.0.37+rev3
## (2024-10-05)

* Update layers/meta-openembedded to dd3d2293ffdf2559f8a433f241765a8ab50cd085 [balena-renovate[bot]]

# v6.0.37+rev2
## (2024-10-05)

* Update balena-os/balena-yocto-scripts to v1.25.51 [balena-renovate[bot]]

# v6.0.37+rev1
## (2024-10-04)


<details>
<summary> Update balena-yocto-scripts to 8385185bfcb1959d75a7858aafc827982ca09825 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.51
> ### (2024-10-04)
> 
> * Update balena-os/leviathan action to v2.31.50 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.50
> ### (2024-10-02)
> 
> * use github app installation token for device repository cloning [Ryan Cooke]
> 
> ## balena-yocto-scripts-1.25.49
> ### (2024-10-01)
> 
> * Only attempt to decrypt if we have encrypted in the build step [Ryan Cooke]
> * Fetch full depth in order to checkout custom meta-balena-refs [Kyle Harding]
> * Encrypt balenaOS artifacts at rest in GitHub [Anton Belodedenko]
> 
> ## balena-yocto-scripts-1.25.48
> ### (2024-10-01)
> 
> * Update actions/checkout action to v4.2.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.47
> ### (Invalid date)
> 
> * patch: Stop persisting credentials in actions/checkout [Vipul Gupta (@vipulgupta2048)]
> 
> ## balena-yocto-scripts-1.25.46
> ### (2024-09-27)
> 
> * use genericx86-64-ext image for testing the workflow [rcooke-warwick]
> 

</details>

# v6.0.37
## (2024-10-04)


<details>
<summary> Update layers/meta-balena to 1f1cb005309c4c7b1f08c472c5c9ee305aedef82 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.37
> ### (2024-10-04)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 3a1a989 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.50
>> #### (2024-10-04)
>> 
>> * Update ubuntu to v24 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.49
>> #### (2024-10-04)
>> 
>> * Update docker/setup-buildx-action digest to c47758b [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.48
>> #### (2024-10-03)
>> 
>> * Update balena-io/balena-cli to v19.0.13 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.47
>> #### (2024-10-03)
>> 
>> * Update docker/setup-buildx-action digest to 8026d2b [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.46
>> #### (2024-10-03)
>> 
>> * Update core/contracts digest to 1fb0b0c [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.45
>> #### (2024-10-03)
>> 
>> * add .git to dockerignore [rcooke-warwick]
>> * remove pull request target trigger from workflows [rcooke-warwick]
>> 
> 
> </details>
> 
> 

</details>

# v6.0.36
## (2024-10-03)


<details>
<summary> Update layers/meta-balena to 41a79d918e5a8b62b88b9e137ce7e47122ca6b28 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.36
> ### (2024-10-01)
> 
> * Update balena-os/balena-yocto-scripts action to v1.25.49 [balena-renovate[bot]]
> 
> ## meta-balena-6.0.35
> ### (Invalid date)
> 
> * tests: cloud: prevent hanging in cloud suite teardown [rcooke-warwick]
> 
> ## meta-balena-6.0.34
> ### (2024-09-27)
> 
> * CI: Update checkout settings [Pagan Gazzard]
> 

</details>

# v6.0.33+rev3
## (2024-10-03)

* Update contracts to 1fb0b0c4e488ba81fcdcfeacfda771730c3dad98 [balena-renovate[bot]]

# v6.0.33+rev2
## (2024-10-02)

* Update balena-os/balena-yocto-scripts to v1.25.50 [balena-renovate[bot]]

# v6.0.33+rev1
## (2024-10-02)

* Add GHA Built Test Deploy workflows [Vipul Gupta (@vipulgupta2048)]

# v6.0.33
## (2024-09-23)


<details>
<summary> Update layers/meta-balena to f2c72d6bbd312821f0bb97897fe7836c525950f7 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.33
> ### (2024-09-22)
> 
> * Override the default commit body for digest updates [Kyle Harding]
> 

</details>

# v6.0.32
## (2024-09-22)


<details>
<summary> Update layers/meta-balena to 8786d755f72c35fb3b332c26b32c3de576d3d0ce [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.32
> ### (2024-09-21)
> 
> * kernel-headers-test: update dockerfile to bullseye [Alex Gonzalez]
> 

</details>

# v6.0.31+rev4
## (2024-09-22)

* Update layers/meta-compulab-bsp to 2cf3285ef48505ae52d2508fac9e84598546fd99 [balena-renovate[bot]]

# v6.0.31+rev3
## (2024-09-21)

* Update layers/meta-compulab-bsp to a3afd15d16c67a5fb04feaae995e557e037670c1 [balena-renovate[bot]]

# v6.0.31+rev2
## (2024-09-21)


<details>
<summary> Update balena-yocto-scripts to 0899d814aa7f25d48825ac701c61e066f7b0c4f5 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.45
> ### (2024-09-19)
> 
> * fix check of finalize value [rcooke-warwick]
> * Improve checking of previous test results [Kyle Harding]
> 

</details>

# v6.0.31+rev1
## (2024-09-21)

* adapt to updated meta layers [Alex Gonzalez]
* Update layers/meta-compulab to 9279f5645b6984d93996b19b3bfb02d7abc68b76 [balena-renovate[bot]]

# v6.0.31
## (2024-09-21)


<details>
<summary> Update layers/meta-balena to b3ab5311c0ad999dc896ab5b9a85e48098ddd3dc [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.31
> ### (2024-09-20)
> 
> * mkfs-hostapp-native: update Dockerfile to using trixie [Alex Gonzalez]
> * meta-balena-rust: rust-llvm: backport a fix for build with gcc-13 [Alex Gonzalez]
> 
> ## meta-balena-6.0.30
> ### (2024-09-18)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 17c522f [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.44
>> #### (2024-09-18)
>> 
>> * Update balena-io/balena-cli to v19.0.11 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.0.29+rev1
## (2024-09-19)


<details>
<summary> Update balena-yocto-scripts to 659a7ebd075bb77fb46422d377a68458acbc646d [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.44
> ### (2024-09-18)
> 
> * Update balena-os/leviathan action to v2.31.44 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.43
> ### (2024-09-18)
> 
> * Update balena-os/leviathan action to v2.31.43 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.42
> ### (2024-09-18)
> 
> * only upload artifacts when test_matrix is defined [rcooke-warwick]
> 

</details>

# v6.0.29
## (2024-09-18)


<details>
<summary> Update layers/meta-balena to c702e9376d4424d8df32dff465a4e17ebdf009a9 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.29
> ### (2024-09-18)
> 
> * modemmanager: Fix SIM7100E crash [Florin Sarbu]
> 

</details>

# v6.0.28
## (2024-09-18)


<details>
<summary> Update layers/meta-balena to 7c61b0f1e4af295d412a00d7965b106f4922d4f0 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.28
> ### (2024-09-18)
> 
> * initrdscripts: replace cut by awk for parsing lsblk in cryptsetup hook [Michal Toman]
> 
> ## meta-balena-6.0.27
> ### (2024-09-17)
> 
> * tests:os: Use writeConfigJsonProp helper function [Kyle Harding]
> 
> ## meta-balena-6.0.26
> ### (2024-09-16)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 384eab3 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.43
>> #### (2024-09-16)
>> 
>> * Update balena-os/leviathan-worker to v2.9.47 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.42
>> #### (2024-09-16)
>> 
>> * Update balena-os/leviathan-worker to v2.9.46 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.41
>> #### (2024-09-13)
>> 
>> * Update balena-io/balena-cli to v19.0.10 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.40
>> #### (2024-09-12)
>> 
>> * Update balena-io/balena-cli to v19.0.9 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.39
>> #### (2024-09-12)
>> 
>> * Update balena-io/balena-cli to v19.0.8 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.38
>> #### (2024-09-12)
>> 
>> * Update balena-io/balena-cli to v19.0.7 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.37
>> #### (2024-09-12)
>> 
>> * Update balena-os/leviathan-worker to v2.9.45 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.36
>> #### (2024-09-11)
>> 
>> * Update balena-os/leviathan-worker to v2.9.44 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.35
>> #### (2024-09-10)
>> 
>> * Update balena-io/balena-cli to v19.0.5 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.34
>> #### (2024-09-05)
>> 
>> * Always upload reports, especially when tests fail [Kyle Harding]
>> 
>> ### leviathan-2.31.33
>> #### (2024-09-05)
>> 
>> * Update balena-io/balena-cli to v19.0.3 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.32
>> #### (2024-09-03)
>> 
>> * Update balena-io/balena-cli to v19.0.2 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.31
>> #### (2024-09-02)
>> 
>> * Update actions/upload-artifact digest to 5076954 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.30
>> #### (2024-09-02)
>> 
>> * Update balena-io/balena-cli to v19.0.1 [balena-renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v6.0.25
## (2024-09-13)


<details>
<summary> Update layers/meta-balena to 743309ff6019a6b956ad21f73ced5ae5673f2b1b [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.25
> ### (2024-09-13)
> 
> * initrdscripts: Make cryptsetup fail hard in unexpected conditions [Michal Toman]
> 

</details>

# v6.0.24
## (2024-09-13)


<details>
<summary> Update layers/meta-balena to 99684cda8ebe27dc5c5882ebc410b525d606b632 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.24
> ### (2024-09-13)
> 
> * common: fix return in commit_apply-dbx HUP hook [Joseph Kogut]
> 

</details>

# v6.0.23+rev1
## (2024-09-13)


<details>
<summary> Update balena-yocto-scripts to 0684ef25f676baddd6c55a504b575776269588de [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.41
> ### (2024-09-12)
> 
> * Update balena-os/leviathan action to v2.31.40 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.40
> ### (2024-09-12)
> 
> * Update balena-os/leviathan action to v2.31.37 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.39
> ### (2024-09-11)
> 
> * Update actions/create-github-app-token action to v1.11.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.38
> ### (2024-09-09)
> 
> * Include semver when bumping leviathan action [Kyle Harding]
> 
> ## balena-yocto-scripts-1.25.37
> ### (2024-09-05)
> 
> * Update balena-os/leviathan digest to 8fb47f2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.36
> ### (2024-09-05)
> 
> * Update balena-os/leviathan digest to 5db2b5d [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.35
> ### (2024-09-04)
> 
> * Update balena-os/leviathan digest to da52396 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.34
> ### (2024-09-04)
> 
> * Update actions/create-github-app-token action to v1.10.4 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.33
> ### (2024-09-02)
> 
> * Update balena-os/leviathan digest to d8572e2 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.32
> ### (2024-09-02)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.31
> ### (2024-09-01)
> 
> * Update actions/upload-artifact action to v4.4.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.30
> ### (2024-09-01)
> 
> * Update balena-os/leviathan digest to ff6a079 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.29
> ### (2024-09-01)
> 
> * Restrict runners via yocto label, not 16cpu [Kyle Harding]
> 
> ## balena-yocto-scripts-1.25.28
> ### (Invalid date)
> 
> * checkout private contracts for test job [rcooke-warwick]
> 
> ## balena-yocto-scripts-1.25.27
> ### (2024-08-29)
> 
> * use apt-get to install s4cmd instead of pip [rcooke-warwick]
> 
> ## balena-yocto-scripts-1.25.26
> ### (2024-08-27)
> 
> * Fix if condition for checking merge commit test results [rcooke-warwick]
> 

</details>

# v6.0.23
## (2024-09-13)


<details>
<summary> Update layers/meta-balena to b81a2d7084cb519aa78b5d56a96ca571150df63b [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.23
> ### (2024-09-12)
> 
> * tests:os: Avoid setting apiEndpoint for unmanaged tests [Kyle Harding]
> 
> ## meta-balena-6.0.22
> ### (2024-09-12)
> 
> * Update balena-os/balena-yocto-scripts action to v1.25.39 [balena-renovate[bot]]
> 
> ## meta-balena-6.0.21
> ### (2024-09-01)
> 
> * Update balena-os/balena-yocto-scripts action to v1.25.30 [balena-renovate[bot]]
> 
> ## meta-balena-6.0.20
> ### (2024-09-01)
> 
> * tests: config: restore both network options to false [Kyle Harding]
> 
> ## meta-balena-6.0.19
> ### (2024-09-01)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.6.1 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.6.1
>> #### (2024-08-29)
>> 
>> * Remove unused patchDevice function [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.6.0
>> #### (2024-08-28)
>> 
>> * Add support for redsocks dnsu2t config [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.0.18
> ### (2024-09-01)
> 
> * Update balena-os/balena-yocto-scripts action to v1.25.28 [balena-renovate[bot]]
> 
> ## meta-balena-6.0.17
> ### (2024-09-01)
> 
> * Update Pin balena-os/balena-yocto-scripts action to a3dfa26 [balena-renovate[bot]]
> 
> ## meta-balena-6.0.16
> ### (2024-08-29)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to ff6a079 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.29
>> #### (2024-08-29)
>> 
>> * Update core/contracts digest to 59752b7 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.28
>> #### (2024-08-29)
>> 
>> * Update balena-os/leviathan-worker to v2.9.43 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.27
>> #### (2024-08-29)
>> 
>> * Update docker/setup-buildx-action digest to 988b5a0 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.26
>> #### (2024-08-29)
>> 
>> * specify ipv4 localhost for balena tunnel [rcooke-warwick]
>> * Move balena-cli download to a build stage with renovate management [Kyle Harding]
>> * core: update CLI to 19.0.0 [rcooke-warwick]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.0.15
> ### (2024-08-29)
> 
> * remove up-board and cl-som-imx8 [rcooke-warwick]
> * Add GHA workflows for additional device types [Kyle Harding]
> 
> ## meta-balena-6.0.14
> ### (2024-08-28)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.5.8 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.5.8
>> #### (2024-08-27)
>> 
>> * Update webpack to v5.94.0 [SECURITY] [balena-renovate[bot]]
>> 
>> ### balena-supervisor-16.5.7
>> #### (2024-08-27)
>> 
>> * Add unit test for usingInferStepsLock [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.5.6
>> #### (2024-08-23)
>> 
>> * Revert PR #2364 [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.5.5
>> #### (2024-08-21)
>> 
>> * Avoid unnecessary config calls during Supervisor init [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.5.4
>> #### (2024-08-16)
>> 
>> * Add kmod to runtime-base [Joseph Kogut]
>> 
>> ### balena-supervisor-16.5.3
>> #### (2024-08-08)
>> 
>> * Do not write `noProxy` to redsocks.conf [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.5.2
>> #### (2024-08-07)
>> 
>> * Verify that LED_FILE exists on blinking setup [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.5.1
>> #### (2024-08-05)
>> 
>> * Avoid leaking memory on deep promise recursions [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.5.0
>> #### (Invalid date)
>> 
>> * Use promises for setup/writing for logging backend [Felipe Lalanne]
>> * Improve the LogBackend interface [Felipe Lalanne]
>> * Use stream pipeline instead of pipe [Felipe Lalanne]
>> * Do not use DB to store container logs info [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v6.0.13+rev1
## (2024-08-27)


<details>
<summary> Update balena-yocto-scripts to 58b4dd401dd6dd27262675b8061c7fddf5a593d4 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.25
> ### (2024-08-23)
> 
> * Add unique unique identifiers to summary job [Kyle Harding]
> 

</details>

# v6.0.13
## (2024-08-26)


<details>
<summary> Update layers/meta-balena to f95917dab4a9e2f6b7e6830c22ba26d461fac816 [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.13
> ### (2024-08-26)
> 
> * classes/image_types_balena: Add support for device specific boot filesystem options [Alexandru Costache]
> 

</details>

# v6.0.12
## (2024-08-24)


<details>
<summary> Update layers/meta-balena to a8d6ff62e7ab5bc1f8b1d0a6a8d06d6da84e11af [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.12
> ### (2024-08-23)
> 
> * Update balena-os/balena-yocto-scripts action to v1.25.25 [balena-renovate[bot]]
> 
> ## meta-balena-6.0.11
> ### (2024-08-21)
> 
> * Update balena-os/balena-yocto-scripts action to v1.25.24 [balena-renovate[bot]]
> 
> ## meta-balena-6.0.10
> ### (2024-08-14)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.4.6 [balena-renovate[bot]] </summary>
> 
>> ### balena-supervisor-16.4.6
>> #### (Invalid date)
>> 
>> * Update semver to v7.6.3 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.4.5
>> #### (2024-07-25)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.74 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.0.9
> ### (2024-08-14)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to f4e9332 [balena-renovate[bot]] </summary>
> 
>> ### leviathan-2.31.25
>> #### (2024-08-06)
>> 
>> * Update actions/upload-artifact digest to 834a144 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.24
>> #### (2024-08-06)
>> 
>> * Update core/contracts digest to 6d69a05 [balena-renovate[bot]]
>> 
>> ### leviathan-2.31.23
>> #### (2024-07-23)
>> 
>> * core: remove nested retries in getDutIp function [rcooke-warwick]
>> 
>> ### leviathan-2.31.22
>> #### (2024-07-23)
>> 
>> * patch: Add migration & secureboot options to e2e test suite [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.31.21
>> #### (2024-07-22)
>> 
>> * Update docker/setup-buildx-action digest to aa33708 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.0.8
> ### (2024-08-14)
> 
> * tests: os: add check for iptables rules [rcooke-warwick]
> 

</details>

# v6.0.7+rev2
## (2024-08-22)


<details>
<summary> Update contracts to 59752b7f99c1e5576c605a2f4188f9661468319f [balena-renovate[bot]] </summary>

> ## contracts-2.0.113
> ### (2024-08-20)
> 
> * iotdin-imx8p: Update the devices contract [Valentin Raevsky]
> 
> ## contracts-2.0.112
> ### (2024-08-19)
> 
> * Add support for Ubuntu Noble [ruffsl]
> 

</details>

# v6.0.7+rev1
## (2024-08-21)


<details>
<summary> Update balena-yocto-scripts to 0ae0c767ca81526e1f50d702159f5d86ceebee75 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.24
> ### (2024-08-21)
> 
> * ensure "force-finalize" guarantees a finalized release [rcooke-warwick]
> * update example workflow to use "deploy-environment" input [rcooke-warwick]
> * remove "deploy-esr" input [rcooke-warwick]
> * remove "deploy-s3" input [rcooke-warwick]
> * remove "deploy-hostapp" and add "force-finalize" and "finalize-on-push-if-tests-passed" [rcooke-warwick]
> * rename "envinroment" input to "deploy-environment" for clarity [rcooke-warwick]
> * remove os-dev input [rcooke-warwick]
> 
> ## balena-yocto-scripts-1.25.23
> ### (2024-08-15)
> 
> * Add mermaid flowchart to yocto workflow README [Kyle Harding]
> 

</details>

# v6.0.7
## (2024-08-12)


<details>
<summary> Update layers/meta-balena to cd2ee87b79d8b8edadc424084593a4ad9b69cb4f [balena-renovate[bot]] </summary>

> ## meta-balena-6.0.7
> ### (2024-08-09)
> 
> * modemmanager: Fix Quectel modems initialization bug [Florin Sarbu]
> 

</details>

# v6.0.6+rev7
## (2024-08-12)


<details>
<summary> Update balena-yocto-scripts to 8450f5dfee536fe1cc26fda70916875857a7106f [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.22
> ### (2024-08-12)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.0.6+rev6
## (2024-08-08)


<details>
<summary> Update contracts to bb77690aa0498f1060b64bebc183aea4fafb57e7 [balena-renovate[bot]] </summary>

> ## contracts-2.0.111
> ### (2024-08-08)
> 
> * patch: Add versionList to OpenJDK [Vipul Gupta (@vipulgupta2048)]
> 
> ## contracts-2.0.110
> ### (2024-08-07)
> 
> * Add CompuLab iotdin-imx8p to harware contract. [Valentin Raevsky]
> 

</details>

# v6.0.6+rev5
## (2024-08-07)


<details>
<summary> Update contracts to 6d69a05508a9232ba593962c62dc9dd133dee616 [balena-renovate[bot]] </summary>

> ## contracts-2.0.109
> ### (2024-08-06)
> 
> * hw.device-type: Update provisioning instructions for AGX Orin 64GB [Alexandru]
> 

</details>

# v6.0.6+rev4
## (2024-08-07)


<details>
<summary> Update balena-yocto-scripts to 7d0bda80dd3e21bef15fe91b085fe183923c1c94 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.21
> ### (2024-08-06)
> 
> * Update balena-os/leviathan digest to f4e9332 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.20
> ### (2024-08-06)
> 
> * Update actions/upload-artifact action to v4.3.6 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.19
> ### (2024-08-06)
> 
> * Update balena-os/leviathan digest to a16cf0f [balena-renovate[bot]]
> 

</details>

# v6.0.6+rev3
## (2024-08-05)


<details>
<summary> Update contracts to 1d499fe7d33791e1ac6dccfe031e178b7d520bb4 [balena-renovate[bot]] </summary>

> ## contracts-2.0.108
> ### (2024-07-25)
> 
> * hw.device-type: Add new device-type Jetson AGX Orin 64GB Devkit [Alexandru Costache]
> 
> ## contracts-2.0.107
> ### (2024-07-15)
> 
> * beagleplay: Fix provisioning instructions [Alexandru]
> 

</details>

# v6.0.6+rev2
## (2024-08-05)


<details>
<summary> Update balena-yocto-scripts to 730286256ce2ff6db73bce2b8289d2199596269e [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.18
> ### (2024-08-05)
> 
> * Update actions/upload-artifact action to v4.3.5 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.17
> ### (2024-08-05)
> 
> * Update Lock file maintenance [balena-renovate[bot]]
> 

</details>

# v6.0.6+rev1
## (2024-08-02)


<details>
<summary> Update balena-yocto-scripts to 7736d3807540afb6646b435117bffa2377ac0156 [balena-renovate[bot]] </summary>

> ## balena-yocto-scripts-1.25.16
> ### (Invalid date)
> 
> * Update docker/login-action action to v3.3.0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.15
> ### (Invalid date)
> 
> * Update actions/upload-artifact action to v4.3.4 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.14
> ### (2024-07-29)
> 
> * Update balena-os/leviathan digest to 36aafe0 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.13
> ### (2024-07-29)
> 
> * Update actions/checkout action to v4.1.7 [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.12
> ### (2024-07-29)
> 
> * Update Pin dependencies [balena-renovate[bot]]
> 
> ## balena-yocto-scripts-1.25.11
> ### (2024-07-29)
> 
> * revovate: change config to use balena-io template [rcooke-warwick]
> 
> ## balena-yocto-scripts-1.25.10
> ### (2024-07-23)
> 
> * By default, deploy hostapp on push only [Leandro Motta Barros]
> 
> ## balena-yocto-scripts-1.25.9
> ### (2024-07-22)
> 
> * use token to fetch private contracts [rcooke-warwick]
> * unroll balena_lib_build_contract function [rcooke-warwick]
> * unroll balena_api_is_dt_private function [rcooke-warwick]
> 

</details>

# v6.0.6
## (2024-08-02)


<details>
<summary> Update layers/meta-balena to 137a7882c5f56d505ee5c757cedfb27ab20d89a8 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-6.0.6
> ### (2024-07-25)
> 
> * patch: Fix broken links in CDS Docs [Vipul Gupta]
> 
> ## meta-balena-6.0.5
> ### (2024-07-22)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.4.4 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.4.4
>> #### (2024-07-17)
>> 
>> * Improve log message typing [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.4.3
>> #### (2024-07-16)
>> 
>> * Logs: only truncate the message if it's possible it will need it [Pagan Gazzard]
>> * Logs: skip setting default values if we're dropping as an invalid log [Pagan Gazzard]
>> * Logs: only call `Date.now()` if a timestamp is not already present [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.4.2
>> #### (2024-07-16)
>> 
>> * Cleanup images after state-engine tests [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.0.4
> ### (2024-07-22)
> 
> * Update balena-os/balena-yocto-scripts action to v1.25.8 [Self-hosted Renovate Bot]
> 
> ## meta-balena-6.0.3
> ### (2024-07-22)
> 
> * Update docker API version to match the v20.10 engine version [Alex Gonzalez]
> * conf: distro: set default docker API version [Alex Gonzalez]
> 
> ## meta-balena-6.0.2
> ### (2024-07-19)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 081cbeb [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.31.20
>> #### (2024-07-15)
>> 
>> * Update core/contracts digest to 17b44ca [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.19
>> #### (2024-07-12)
>> 
>> * Update core/contracts digest to 773c77c [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.18
>> #### (2024-07-12)
>> 
>> * client: use /start endpoint of worker to reserve worker if IDLE immediately [rcooke-warwick]
>> 
> 
> </details>
> 
> 
> ## meta-balena-6.0.1
> ### (2024-07-19)
> 
> * NetworkManager: remove duplicate rules in shared dispatcher script [Michal Toman]
> 
> ## meta-balena-6.0.0
> ### (2024-07-19)
> 
> * common: remove module compression bbclass [Joseph Kogut]
> * kernel-balena: enable zstd module compression [Joseph Kogut]
> * image-balena: support zst compressed modules [Joseph Kogut]
> * kmod: enable zstd [Joseph Kogut]
> 
> ## meta-balena-5.4.1
> ### (2024-07-17)
> 
> * Add build-only GHA workflows for missing devices [Kyle Harding]
> 
> ## meta-balena-5.4.0
> ### (2024-07-13)
> 
> * classes: kernel-balena: remove configuration warnings for 6.1 [Alex Gonzalez]
> * classes: balena-bootloader: add USB configuration dependencies [Alex Gonzalez]
> * initrscripts: migrate: use configuration file to specify post-install action [Alex Gonzalez]
> * resin-init-flasher: use configuration file to specify post-install action [Alex Gonzalez]
> * tests: secureboot: add RPI specialization [Alex Gonzalez]
> 

</details>

# v5.3.28+rev4
## (2024-07-22)


<details>
<summary> Update balena-yocto-scripts to d59fac4cce1dcff0b423ac97aeccbd7f4486b9c2 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.25.8
> ### (2024-07-17)
> 
> * Use env vars BALENA_HOST and BALENACLOUD_SSH_URL when provided [Kyle Harding]
> 
> ## balena-yocto-scripts-1.25.7
> ### (2024-07-16)
> 
> * Fix handling of empty test matrix input [Kyle Harding]
> 
> ## balena-yocto-scripts-1.25.6
> ### (2024-07-15)
> 
> * Use App Installation tokens so we can clone private submodules [Kyle Harding]
> 

</details>

# v5.3.28+rev3
## (2024-07-22)

* Update .gitmodules with submodule branch information [Kyle Harding]

# v5.3.28+rev2
## (2024-07-12)


<details>
<summary> Update contracts to 773c77cc902a5896a8fa75663d2aa661c0f4e1e3 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.106
> ### (2024-07-12)
> 
> * hw.device-type: Disable bluetooth until this feature is officially supported [delhiryder]
> 

</details>

# v5.3.28+rev1
## (2024-07-11)


<details>
<summary> Update balena-yocto-scripts to 09a174bf33ea56788ac4b483fdf1b7828c118f23 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.25.5
> ### (2024-07-08)
> 
> * only login to s3 if deploying to s3 [rcooke-warwick]
> 
> ## balena-yocto-scripts-1.25.4
> ### (2024-07-06)
> 
> * balena-deploy: deploy secure boot lock artifacts if available [Alex Gonzalez]
> 

</details>

# v5.3.28
## (2024-07-11)


<details>
<summary> Update layers/meta-balena to 4c376535a83f0b22b9757d835c4a7029cd758a77 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.3.28
> ### (2024-07-10)
> 
> * Add GHA yocto workflows for common device types [Kyle Harding]
> 
> ## meta-balena-5.3.27
> ### (2024-07-07)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 60b559c [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.31.17
>> #### (2024-07-05)
>> 
>> * Update actions/upload-artifact digest to 0b2256b [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.16
>> #### (2024-07-04)
>> 
>> * Update docker/setup-buildx-action digest to 4fd8129 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.15
>> #### (2024-06-24)
>> 
>> * patch: Remove internal presentation link to testbot [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.31.14
>> #### (2024-06-24)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.13
>> #### (2024-06-19)
>> 
>> * Update balena-os/leviathan-worker to v2.9.41 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.12
>> #### (2024-06-19)
>> 
>> * Docs: Fix endpoint name from s/status/state [Vipul Gupta]
>> 
>> ### leviathan-2.31.11
>> #### (2024-06-17)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.10
>> #### (2024-06-14)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.9
>> #### (2024-06-14)
>> 
>> * Update core/contracts digest to 8adfb6d [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.8
>> #### (2024-06-14)
>> 
>> * Update actions/checkout digest to 692973e [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.7
>> #### (2024-06-14)
>> 
>> * Update balena-os/leviathan-worker to v2.9.40 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.6
>> #### (2024-06-14)
>> 
>> * allow for secureboot flasher env var for non-qemu runs [rcooke-warwick]
>> 
>> ### leviathan-2.31.5
>> #### (2024-06-02)
>> 
>> * Update core/contracts digest to 94c4f90 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.4
>> #### (2024-05-27)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.3
>> #### (2024-05-24)
>> 
>> * Update actions/upload-artifact digest to 6546280 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.2
>> #### (2024-05-23)
>> 
>> * Update Pin docker/setup-buildx-action action to d70bba7 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.31.1
>> #### (2024-05-23)
>> 
>> * Client: Update alpine packages before installing packages [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.31.0
>> #### (2024-05-23)
>> 
>> * minor: Add leviathan GitHub Action [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.30.22
>> #### (2024-05-20)
>> 
>> * Update actions/checkout digest to a5ac7e5 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.21
>> #### (2024-05-20)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.20
>> #### (2024-05-13)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.19
>> #### (2024-05-08)
>> 
>> * Update actions/checkout digest to 44c2b7a [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.18
>> #### (2024-05-07)
>> 
>> * Update balena-os/leviathan-worker to v2.9.39 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.17
>> #### (2024-05-06)
>> 
>> * Update balena-os/leviathan-worker to v2.9.38 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.16
>> #### (2024-05-06)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.15
>> #### (2024-05-06)
>> 
>> * patch: Replace environment switcher in e2e config.js [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.30.14
>> #### (2024-04-29)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.13
>> #### (2024-04-25)
>> 
>> * Update actions/upload-artifact digest to 6546280 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.12
>> #### (2024-04-25)
>> 
>> * Update actions/checkout digest to 0ad4b8f [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.3.26
> ### (2024-07-07)
> 
> * tests: secureboot: rename resetWorker() to resetDUT() [Alex Gonzalez]
> * tests: secureboot: refactor to facilitate extension [Alex Gonzalez]
> 
> ## meta-balena-5.3.25
> ### (2024-07-06)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.4.1 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.4.1
>> #### (2024-07-05)
>> 
>> * Remove custom typings for docker-delta [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.4.0
>> #### (2024-07-04)
>> 
>> * Refactor host-config to be its own module [Christina Ying Wang]
>> * Add HostConfig.parse method [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v5.3.24+rev2
## (2024-07-05)


<details>
<summary> Update balena-yocto-scripts to 7e492de8e573786e21bb2dc14c7d2af89f6b1d54 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.25.3
> ### (2024-07-05)
> 
> * use workflow run of PR head instead of statuses to determine test results [rcooke-warwick]
> 

</details>

# v5.3.24+rev1
## (2024-07-05)


<details>
<summary> Update balena-yocto-scripts to 32b15f1729158dec8046b9861da37062c68ff292 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.25.2
> ### (2024-07-03)
> 
> * Remove dry-run flag from S3 upload [Kyle Harding]
> 
> ## balena-yocto-scripts-1.25.1
> ### (2024-07-03)
> 
> * Fix actionlint errors and warnings in shell steps [Kyle Harding]
> 
> ## balena-yocto-scripts-1.25.0
> ### (2024-07-03)
> 
> * Do not run any tests by default unless provided by calling workflow [Kyle Harding]
> 

</details>

# v5.3.24
## (2024-07-05)


<details>
<summary> Update layers/meta-balena to e1d709a6f00e8dd3271a3c84d9fb6430cedec485 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.3.24
> ### (2024-07-04)
> 
> * workflows: fix linter errors [Alex Gonzalez]
> 

</details>

# v5.3.23
## (2024-07-03)


<details>
<summary> Update layers/meta-balena to e6c2037615db74af70250c5d3351c44e2ee31fbb [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.3.23
> ### (2024-07-02)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.3.17 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.3.17
>> #### (2024-06-25)
>> 
>> * Fix engine deadlock on network+service change [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.3.16
>> #### (2024-06-17)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.72 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.3.22
> ### (2024-07-01)
> 
> * initrdscripts: make the kexec script fail hard in unexpected states [Michal Toman]
> 
> ## meta-balena-5.3.21
> ### (2024-06-13)
> 
> * initrdscripts: Allow passing extra kernel arguments to kexec [Michal Toman]
> 
> ## meta-balena-5.3.20
> ### (2024-06-11)
> 
> * hostapp-update-hooks: Re-add check for UEFI to signed-update hook [Michal Toman]
> 

</details>

# v5.3.19+rev7
## (2024-07-03)


<details>
<summary> Update balena-yocto-scripts to da6fe23e89509549866b16cbc6ff404980a189c0 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.24.3
> ### (2024-07-02)
> 
> * patch: No upload to GH artifacts when PR is closed [Vipul Gupta (@vipulgupta2048)]
> 

</details>

# v5.3.19+rev6
## (2024-07-02)

* Update layers/meta-openembedded to 6ff0748a4741517519a281985fc3cd95dadb633e [Self-hosted Renovate Bot]

# v5.3.19+rev5
## (2024-07-02)


<details>
<summary> Update balena-yocto-scripts to 64c93852695af74dc1ddb355da0c8e2ff464638c [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.24.2
> ### (2024-07-02)
> 
> * Fix quoting of $GITHUB_OUTPUT [Leandro Motta Barros]
> 
> ## balena-yocto-scripts-1.24.1
> ### (2024-06-27)
> 
> * Simplify check for secure boot [Leandro Motta Barros]
> 
> ## balena-yocto-scripts-1.24.0
> ### (2024-06-26)
> 
> * Support runner selection in the test matrix [Kyle Harding]
> * Allow both combinatorial and include syntax for test_matrix [Kyle Harding]
> 
> ## balena-yocto-scripts-1.23.1
> ### (2024-06-26)
> 
> * Refactor secrets and variables to use environments [Kyle Harding]
> 

</details>

# v5.3.19+rev4
## (2024-06-20)

* Update layers/meta-openembedded to 8e297cdc841c6cad34097f00a6903ba25edfc153 [Self-hosted Renovate Bot]

# v5.3.19+rev3
## (2024-06-20)


<details>
<summary> Update balena-yocto-scripts to 0164431c7032e80f145464e8cc7becfe8bb8597c [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.23.0
> ### (2024-06-19)
> 
> * Dockerfiles: update balenaCLI version to 18.2.2 [Joseph Kogut]
> * Dockerfile_yocto-build-env: bump base image to 22.04 [Joseph Kogut]
> 

</details>

# v5.3.19+rev2
## (2024-06-15)

* Update layers/meta-openembedded to 0560b848996a0feb410a8cd8ca07c60fe2f3b5bc [Self-hosted Renovate Bot]

# v5.3.19+rev1
## (2024-06-15)


<details>
<summary> Update balena-yocto-scripts to bdd131fd36a3edcc9a1bb2af493794ced60379a6 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.22.4
> ### (2024-06-14)
> 
> * Update job conditions to allow non-PR events for internal branches [Kyle Harding]
> * Hardcode environment paths at the job level [Kyle Harding]
> * Replace test inputs with a single JSON matrix input [Kyle Harding]
> 
> ## balena-yocto-scripts-1.22.3
> ### (2024-06-13)
> 
> * jenkins_generate_ami: pass yocto scripts version as an env var to helper container [rcooke-warwick]
> 
> ## balena-yocto-scripts-1.22.2
> ### (2024-06-12)
> 
> * Update the triggers on the example test workflow [Kyle Harding]
> 
> ## balena-yocto-scripts-1.22.1
> ### (2024-06-07)
> 
> * Prevent duplicate workflow runs for multiple triggers [Kyle Harding]
> * Add catchall job to yocto-build-deploy for merge requirements [Kyle Harding]
> 
> ## balena-yocto-scripts-1.22.0
> ### (2024-06-06)
> 
> * Create workflow to build and deploy balenaOS [Kyle Harding]
> 

</details>

# v5.3.19
## (2024-06-10)


<details>
<summary> Update layers/meta-balena to 6d6ebe2b54ad45236c5fe53c1cc046cf350efdbe [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.3.19
> ### (2024-06-10)
> 
> * kernel-balena: do not use cache for signed kernel modules [Alex Gonzalez]
> 
> ## meta-balena-5.3.18
> ### (2024-06-10)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.3.15 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.3.15
>> #### (2024-06-10)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.71 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.3.17
> ### (2024-06-09)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.3.14 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.3.14
>> #### (2024-06-09)
>> 
>> * Update got to v14.4.1 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.3.13
>> #### (2024-06-05)
>> 
>> * Split target state set/get into separate module [Felipe Lalanne]
>> * Move device-state.ts into the device-state/index.ts [Felipe Lalanne]
>> * Move device-state/target state to api-binder/poll [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.3.12
>> #### (2024-06-03)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.70 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.3.16
> ### (2024-06-06)
> 
> * Work around uuid file corruption in balenaEngine health check [Leandro Motta Barros]
> 
> ## meta-balena-5.3.15
> ### (2024-06-05)
> 
> * os-helpers-tpm2: fix empty efivar reads [Joseph Kogut]
> * rollback-health: bind mount EFI partition in old_rootfs [Joseph Kogut]
> * rollback-health: mount securityfs in old_rootfs [Joseph Kogut]
> * os-helpers-tpm2: compute_pcr7 w/ events post separator [Joseph Kogut]
> 
> ## meta-balena-5.3.14
> ### (2024-06-02)
> 
> * rtl8192cu: Remove this unmaintained out-of-tree kernel driver [Florin Sarbu]
> 
> ## meta-balena-5.3.13
> ### (2024-06-01)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.3.11 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.3.11
>> #### (2024-05-27)
>> 
>> * Move OS variant retrieval to config module [Felipe Lalanne]
>> * Do not export balenaApi on api-binder [Felipe Lalanne]
>> * Move api-keys module to src/lib [Felipe Lalanne]
>> * Do not re-export ContractObject on lib/contracts [Felipe Lalanne]
>> * Move Compose(Network|Volume)Config to top level types [Felipe Lalanne]
>> * Move composition types to compose/types [Felipe Lalanne]
>> * Split compose types into interface and implementation [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.3.12
> ### (2024-06-01)
> 
> * patch: Add Test Suite specific config for GHA [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-5.3.11
> ### (2024-05-27)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.3.10 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.3.10
>> #### (2024-05-27)
>> 
>> * Update got to v14.3.0 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.3.9
>> #### (2024-05-27)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.69 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v5.3.10+rev3
## (2024-06-06)


<details>
<summary> Update contracts to 8adfb6d81fb673d26e3ab7038b3ef2264c1d1fe7 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.105
> ### (2024-06-06)
> 
> * sw.os+hw.device-type: Update Jetson Orin distro configs for L4T 35.5.0 repositories [Alexandru Costache]
> 
> ## contracts-2.0.104
> ### (2024-06-02)
> 
> * jetson-orin-nano-seeed-j3010: Specify RAM size for the Seeed J3010 [Alexandru Costache]
> * jetson-orin-nano-seeed-j3010: add Seeed J3010 device-type [Alex Suykov]
> 

</details>

# v5.3.10+rev2
## (2024-05-25)

* Update layers/meta-openembedded to 70b217ecc812296d98e1aa027a7d182a8019dded [Self-hosted Renovate Bot]

# v5.3.10+rev1
## (2024-05-25)


<details>
<summary> Update contracts to d06ad25196f67c4d20ad309941192fdddf80e307 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.103
> ### (2024-04-11)
> 
> * Remove Ubuntu Lunar 23.04 since it's EOL [Thodoris Greasidis]
> 
> ## contracts-2.0.102
> ### (2024-04-11)
> 
> * Remove Fedora 36 since it's EOL [Thodoris Greasidis]
> 
> ## contracts-2.0.101
> ### (2024-04-10)
> 
> * Remove outdated jdk & jre 8 [Thodoris Greasidis]
> * Remove python 3.7.16 since it's in EOL [Thodoris Greasidis]
> * Remove node v14 & v16 since they are EOL [Thodoris Greasidis]
> 
> ## contracts-2.0.100
> ### (2024-04-08)
> 
> * Add Advantech ECU1370 to hardware contract. [Lisandro Pérez Meyer]
> 
> ## contracts-2.0.99
> ### (2024-04-07)
> 
> * Add node v20.12.0 for debian [Thodoris Greasidis]
> 
> ## contracts-2.0.98
> ### (2024-03-26)
> 
> * hw.device-type: Add bluechiptechnology-db1 [crichardson]
> 

</details>

# v5.3.10
## (2024-05-25)


<details>
<summary> Update layers/meta-balena to 2e3a5bf77eef509e80c73cf1428341c4383d86d9 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.3.10
> ### (2024-05-24)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.3.8 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.3.8
>> #### (2024-05-24)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.68 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.3.7
>> #### (2024-05-24)
>> 
>> * Update sinon to v18 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.3.6
>> #### (2024-05-20)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.67 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.3.9
> ### (2024-05-24)
> 
> * NetworkManager: do not use FW rule numbers in shared dispatcher script [Michal Toman]
> 
> ## meta-balena-5.3.8
> ### (2024-05-23)
> 
> * tests: safe-reboot: fetch and modify target state [rcooke-warwick]
> 

</details>

# v5.3.7
## (2024-05-22)


<details>
<summary> Update layers/meta-balena to 98a8dc813fb1df71c510732e14fa31446ef883e6 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.3.7
> ### (2024-05-22)
> 
> * tests: os: modem: fix curl command [rcooke-warwick]
> 
> ## meta-balena-5.3.6
> ### (2024-05-20)
> 
> * peak: Update to version 8.17.0 [Florin Sarbu]
> 
> ## meta-balena-5.3.5
> ### (2024-05-16)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.3.5 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.3.5
>> #### (2024-05-13)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.66 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.3.4
>> #### (2024-05-12)
>> 
>> * Update semver to v7.6.2 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.3.3
>> #### (2024-05-10)
>> 
>> * Update semver to v7.6.1 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.3.2
>> #### (2024-05-06)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.65 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.3.1
>> #### (2024-05-01)
>> 
>> * Update @balena/contrato to 0.9.4 [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.3.0
>> #### (Invalid date)
>> 
>> * Add rpi support to balenaOS secure boot [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.37
>> #### (2024-04-29)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.63 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.36
>> #### (2024-04-29)
>> 
>> * Remove unused event-stream dependency [Christina Ying Wang]
>> * Update io-ts to 2.2.20, io-ts-reporters to 2.0.1, fp-ts to 2.16.5 [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.35
>> #### (2024-04-29)
>> 
>> * Update @types dependencies [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.2.34
>> #### (2024-04-29)
>> 
>> * Dev: update husky to v9 [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.2.33
>> #### (2024-04-26)
>> 
>> * Update docker related dependencies [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.2.32
>> #### (2024-04-26)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.62 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.31
>> #### (2024-04-26)
>> 
>> * Move lib/fs-utils tests to testfs [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.30
>> #### (2024-04-24)
>> 
>> * Update supertest to v7 [Christina Ying Wang]
>> * Update fork-ts-checker-webpack-plugin to v9 [Christina Ying Wang]
>> * Update yargs to v17, tar-stream to v3 [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.29
>> #### (2024-04-24)
>> 
>> * Refactor MDNS resolver into a module [Felipe Lalanne]
>> * Fix mdnsResolver import [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.2.28
>> #### (2024-04-23)
>> 
>> * Gracefully handle multiple reboot/shutdown requests [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.27
>> #### (2024-04-23)
>> 
>> * Update ts-node to v10 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.26
>> #### (2024-04-23)
>> 
>> * Remove unnecessary @types packages [Christina Ying Wang]
>> * Update knex to 3.1.0 [Christina Ying Wang]
>> * Update json-mask to 2.0.0 [Christina Ying Wang]
>> * Update lint-staged to 15.2.2 [Christina Ying Wang]
>> * Update mocha-pod to 2.0.5 [Christina Ying Wang]
>> * Update mocha to 10.4.0 [Christina Ying Wang]
>> * Update rewire to 7, @balena/lint to 8 [Christina Ying Wang]
>> * Update nodemon to 3.1.0 [Christina Ying Wang]
>> * Update sinon to 17 [Christina Ying Wang]
>> * Update systeminformation to 5.22.7 [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.25
>> #### (2024-04-19)
>> 
>> * Update copy-webpack-plugin to v12 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.24
>> #### (2024-04-19)
>> 
>> * Update webpack-cli to v5 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.23
>> #### (2024-04-19)
>> 
>> * Update got to v14 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.22
>> #### (2024-04-19)
>> 
>> * Update @types/supertest to v6 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.21
>> #### (2024-04-18)
>> 
>> * Remove unused `tmp` dependency [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.2.20
>> #### (2024-04-17)
>> 
>> * Update rimraf [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.19
>> #### (2024-04-17)
>> 
>> * Update semver to v7.6.0 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.18
>> #### (2024-04-15)
>> 
>> * Update event-stream to v3.3.5 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.17
>> #### (2024-04-15)
>> 
>> * Add additional update lock tests for lockOverride & force [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.16
>> #### (2024-04-15)
>> 
>> * Update @types/chai-things to v0.0.38 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.15
>> #### (2024-04-15)
>> 
>> * Update webpack to v5.76.0 [SECURITY] [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.14
>> #### (2024-04-15)
>> 
>> * Disable automerge for major npm devDependencies [Kyle Harding]
>> 
>> ### balena-supervisor-16.2.13
>> #### (2024-04-15)
>> 
>> * Update shell-quote to v1.7.3 [SECURITY] [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.12
>> #### (2024-04-15)
>> 
>> * Update express to v4.19.2 [SECURITY] [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.11
>> #### (2024-04-15)
>> 
>> * Enable npm package management via Renovate [Kyle Harding]
>> 
>> ### balena-supervisor-16.2.10
>> #### (2024-04-15)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.58 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.9
>> #### (2024-04-12)
>> 
>> * Don't follow symlinks when checking for lockfiles [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.8
>> #### (2024-04-12)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.57 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.7
>> #### (2024-04-12)
>> 
>> * Add memory usage healthcheck [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.6
>> #### (2024-04-10)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.55 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.5
>> #### (2024-04-09)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.54 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.4
>> #### (2024-04-09)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.53 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.3
>> #### (2024-04-09)
>> 
>> * Update balena-io/deploy-to-balena-action action to v2.0.52 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.2.2
>> #### (2024-04-08)
>> 
>> * Inherit Renovate settings from balena-io [Kyle Harding]
>> 
>> ### balena-supervisor-16.2.1
>> #### (2024-04-06)
>> 
>> * Fix some RegEx io-ts types [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.2.0
>> #### (2024-04-05)
>> 
>> * Take lock before updating service metadata [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.3.4
> ### (2024-05-12)
> 
> * hostapp-update-hooks: 99-balena-bootloader: Adapt to secure boot [Alex Gonzalez]
> * hostapp-update-hooks: fix linter warnings [Alex Gonzalez]
> * classes: image-balena: use relative path to generate boot fingerprint [Alex Gonzalez]
> * os-helpers: add a helper function to generate fingerprint files [Alex Gonzalez]
> * classes: sign-rsa: add dependencies [Alex Gonzalez]
> * initrdscripts: migrate: allow command line argument configuration [Alex Gonzalez]
> * classes: image-balena: provide board configuration hook [Alex Gonzalez]
> * initrdscripts: abroot: add missing dependency [Alex Gonzalez]
> * classes: kernel-balena: selectively include dmcrypt for signed images [Alex Gonzalez]
> * hostapp-update-hooks: only include os-helpers-sb for signed builds [Alex Gonzalez]
> * hostapp-update-hooks: 1-bootfiles: Check for os-helpers-sb before including [Alex Gonzalez]
> * docs: add secure boot abstractions details [Alex Gonzalez]
> * initrdscripts: fsuuidinit: use file based mutex to avoid race condition [Alex Gonzalez]
> * systemd: update_state_probe: Use a file mutex to avoid race condition [Alex Gonzalez]
> * os-helpers: extend filesystem helper with wait4rm [Alex Gonzalez]
> * os-helpers-fs: regenerate_uuid: skip remounting [Joseph Kogut]
> * resin-init-flasher: replace fatal with fail [Alex Gonzalez]
> * balena-image-bootloader-initramfs: add modules needed for secure boot [Alex Gonzalez]
> * classes: balena-bootloader: add support for encrypted disks mount and kexec [Alex Gonzalez]
> * classes: balena-bootloader: specify a deployment subfolder [Alex Gonzalez]
> * classes: kernel-balena: add secureboot configuration dependencies [Alex Gonzalez]
> * classes: kernel-balena: non-efi device types also use EFI signing for kexec [Alex Gonzalez]
> * classes: sign-efi: allow to configure deployment directory [Alex Gonzalez]
> * classes: sign-efi: support compressed payloads [Alex Gonzalez]
> 
> ## meta-balena-5.3.3
> ### (2024-05-01)
> 
> * docs: elaborate automated testing requirement in board support guide [rcooke-warwick]
> 
> ## meta-balena-5.3.2
> ### (2024-04-25)
> 
> * contributing-device-support.md: Rework repo transfer and autokit requirement steps [Florin Sarbu]
> 
> ## meta-balena-5.3.1
> ### (2024-04-24)
> 
> * tests: os: address race in internet con. sharing tests [rcooke-warwick]
> 
> ## meta-balena-5.3.0
> ### (2024-04-24)
> 
> * hup: signed-update: silence tpm2-tools output [Joseph Kogut]
> * hup: silence mountpoint [Joseph Kogut]
> * hup: signed-update: print predicted PCR values after creating a policy [Joseph Kogut]
> * os-helpers-tpm2: firmware_measures_efibins: silence grep [Joseph Kogut]
> * os-helpers-tpm2: specify TCTI backend [Joseph Kogut]
> * os-helpers-sb: silence 'command -v' [Joseph Kogut]
> * hup: signed-update: update boot files as needed [Joseph Kogut]
> * hup: signed-update: always remove policy directory [Joseph Kogut]
> * os-helpers-tpm2: append event log digests before separator [Joseph Kogut]
> * hostapp-update-hooks: signed-update: fix exit code conditional [Joseph Kogut]
> * os-helpers-tpm2: fix awk syntax error causing unbootable machines [Joseph Kogut]
> 
> ## meta-balena-5.2.10
> ### (2024-04-23)
> 
> * hostapp-update-hooks: check for logging helper [Alex Gonzalez]
> 
> ## meta-balena-5.2.9
> ### (2024-04-22)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 5984adc [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.30.11
>> #### (2024-04-22)
>> 
>> * Update actions/upload-artifact digest to 1746f4a [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.10
>> #### (2024-04-22)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.2.8
> ### (2024-04-17)
> 
> * Test: Unmanaged: Replace ping command in tests with curl [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-5.2.7
> ### (2024-04-16)
> 
> * packagegroup-resin: Install ldd script in balenaOS images [Alexandru]
> 
> ## meta-balena-5.2.6
> ### (2024-04-16)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 0c2f44d [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.30.9
>> #### (2024-04-15)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.8
>> #### (2024-04-11)
>> 
>> * Update core/contracts digest to d06ad25 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.7
>> #### (2024-04-11)
>> 
>> * Update core/contracts digest to bdc5ec8 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.6
>> #### (2024-04-10)
>> 
>> * Update core/contracts digest to 619554d [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.5
>> #### (2024-04-08)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.4
>> #### (2024-04-08)
>> 
>> * Update core/contracts digest to cb7b222 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.3
>> #### (2024-04-04)
>> 
>> * Update balena-os/leviathan-worker to v2.9.37 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.2
>> #### (2024-04-04)
>> 
>> * core/lib/components: Specify Jetson Xavier boot partition indexes [Alexandru Costache]
>> 
>> ### leviathan-2.30.1
>> #### (2024-04-01)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.30.0
>> #### (2024-03-26)
>> 
>> * minor: Add general FAQ to Leviathan [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.29.67
>> #### (2024-03-26)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.66
>> #### (2024-03-26)
>> 
>> * Update core/contracts digest to 8631765 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.65
>> #### (2024-03-21)
>> 
>> * Update core/contracts digest to 2de3526 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.2.5
> ### (2024-04-12)
> 
> * classes: sign-rsa: add class for RSA artifact signing [Alex Gonzalez]
> 
> ## meta-balena-5.2.4
> ### (2024-04-03)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.1.10 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.1.10
>> #### (2024-03-28)
>> 
>> * Add revpi-connect-4 to RPi variants We need the supervisor to be able to manage config.txt changes for the RevPi Connect 4. [Shreya Patel]
>> 
>> ### balena-supervisor-16.1.9
>> #### (2024-03-25)
>> 
>> * Log the full error on device state report failure as it is more useful [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.1.8
>> #### (2024-03-25)
>> 
>> * Set @balena/es-version to es2022 to match tsconfig.json [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.1.7
>> #### (2024-03-25)
>> 
>> * Increase the timeout for auto select family to 5000ms to avoid issues [Pagan Gazzard]
>> 
>> ### balena-supervisor-16.1.6
>> #### (2024-03-18)
>> 
>> * Pin iptables to 1.8.9 (legacy) [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.2.3
> ### (2024-03-22)
> 
> * mv docs/{,uefi-}secure-boot.md [Joseph Kogut]
> * docs: secure-boot: update for PCR7 sealing [Joseph Kogut]
> * os-helpers: compute_pcr7: merge event log digests [Joseph Kogut]
> * Update policy's PCR7 value in hostapp-update hook [Joseph Kogut]
> * os-helpers-tpm2: compute_pcr7: allow overriding efivars [Joseph Kogut]
> * Move policy update to HUP commit hook [Joseph Kogut]
> * rollback-health: move apply-dbx to HUP commit hook [Joseph Kogut]
> * hostapp-hooks: include 0-signed-update only for efi [Joseph Kogut]
> * secure boot: seal luks passphrase w/ PCR7 [Joseph Kogut]
> * os-helpers-tpm2: separate authentication from crypto [Joseph Kogut]
> * tcgtool: new recipe [Joseph Kogut]
> * recipes-bsp: add recipe for GRUB 2.12 [Joseph Kogut]
> * tests: skip bootloader config integrity check [Joseph Kogut]
> * secureboot: enroll kernel hash in db for EFISTUB [Joseph Kogut]
> 

</details>

# v5.2.2+rev4
## (2024-05-07)

* Update BSP layer to Compulab 3.2.2 [Alexandru Costache]
* conf/layer: Remove leftover MM libraries pinning [Alexandru Costache]

# v5.2.2+rev3
## (2024-05-07)


<details>
<summary> Update balena-yocto-scripts to 466d6ec592656bb950a393fc1c7a5d5ff4cf3455 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.21.10
> ### (2024-05-02)
> 
> * balena-deploy: deploy usbboot if available [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.21.9
> ### (Invalid date)
> 
> * balena-lib: improve base tag detection [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.21.8
> ### (2024-04-29)
> 
> * Support commit tags when extracting version tag from git [Kyle Harding]
> 
> ## balena-yocto-scripts-1.21.7
> ### (2024-04-19)
> 
> * Add missing $select for release_asset.asset_key [Thodoris Greasidis]
> 
> ## balena-yocto-scripts-1.21.6
> ### (2024-03-25)
> 
> * Revert "balena-build: avoid using device-type as a prefix in yocto sstate" [Kyle Harding]
> 

</details>

# v5.2.2+rev2
## (2024-03-21)


<details>
<summary> Update contracts to 2de35264348458938cf5c85c28660a58a1e8066a [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.97
> ### (2024-03-21)
> 
> * hw.device-type: Add beagleplay device [delhiryder]
> 
> ## contracts-2.0.96
> ### (2024-03-14)
> 
> * hw.device-type: Add beaglebone-play device [delhiryder]
> 

</details>

# v5.2.2+rev1
## (2024-03-21)


<details>
<summary> Update balena-yocto-scripts to 775e16968edc4c3803834bc524687ae4316ab6e4 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.21.5
> ### (2024-03-14)
> 
> * Merge AMI publishing dependencies into yocto-build-env [Kyle Harding]
> 

</details>

# v5.2.2
## (2024-03-20)


<details>
<summary> Update layers/meta-balena to b551e7d7a37d040165676862dba5a29ff1109b13 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.2.2
> ### (2024-03-20)
> 
> * Update contributing-device-support with balena-info documentation [Alexandru]
> 
> ## meta-balena-5.2.1
> ### (2024-03-18)
> 
> * networkmanager: Wait for iptables lock in shared dispatcher script [Michal Toman]
> 
> ## meta-balena-5.2.0
> ### (2024-03-16)
> 
> * Update NetworkManager to version 1.46.0 [Florin Sarbu]
> 

</details>

# v5.1.54
## (2024-03-14)


<details>
<summary> Update layers/meta-balena to 2cef02167e0e780d1e96da0f801f1f4d5e27e79f [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.54
> ### (2024-03-13)
> 
> * mkfs-hostapp-native: Disable iptables features in yocto balena daemon [Kyle Harding]
> 
> ## meta-balena-5.1.53
> ### (2024-03-12)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.1.5 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.1.5
>> #### (2024-03-12)
>> 
>> * Update fatrw to v0.2.21 [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.52
> ### (2024-03-11)
> 
> * images: balena-image-initramfs: remove uneeded kernel image [Alex Gonzalez]
> * classes: kernel-balena-noimage: add extra space [Alex Gonzalez]
> 
> ## meta-balena-5.1.51
> ### (2024-03-08)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16.1.4 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.1.4
>> #### (2024-03-08)
>> 
>> * Update balena-register-device and its deps [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.1.3
>> #### (2024-03-07)
>> 
>> * Remove dependency on @balena/happy-eyeballs [Felipe Lalanne]
>> * Update Node to v20 [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.1.2
>> #### (2024-03-06)
>> 
>> * Update typescript to v5 [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.1.1
>> #### (2024-03-04)
>> 
>> * Update @balena/lint to v7 [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.50
> ### (2024-03-07)
> 
> * tests/device-tree: Rework to account for new form of setting dtoverlay in config.txt by the supervisor [Florin Sarbu]
> 
> ## meta-balena-5.1.49
> ### (2024-03-06)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to a677d89 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.64
>> #### (2024-03-04)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.48
> ### (2024-03-06)
> 
> * hostapp-update-hooks: Soft include balena-config-defaults [Michal Toman]
> 

</details>

# v5.1.47+rev3
## (2024-03-14)


<details>
<summary> Update balena-yocto-scripts to 97ebe58289e398c96dbc6f789e0119010b85da7f [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.21.4
> ### (2024-03-13)
> 
> * balena-build: avoid using device-type as a prefix in yocto sstate [Kyle Harding]
> 

</details>

# v5.1.47+rev2
## (2024-03-05)

* pass input parameters to common esr workflow [Alex Gonzalez]

# v5.1.47+rev1
## (2024-03-04)

* Update balena-os/github-workflows to v0.0.27 [Self-hosted Renovate Bot]

# v5.1.47
## (2024-03-04)


<details>
<summary> Update layers/meta-balena to 6accf97a7c0276a78d47b8d5fa93c515f31d24c2 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.47
> ### (2024-03-03)
> 
> * classes: kernel-balena: fix secureboot append [Alex Gonzalez]
> * classes: kernel-balena: correct dmcrypt dependencies [Alex Gonzalez]
> * classes: kernel-balena: separate kexec configuration [Alex Gonzalez]
> * kernel-balena: remove EFI specific settings [Alex Gonzalez]
> * kernel-balena: separate EFI specific secure boot configurations [Alex Gonzalez]
> * kernel-balena: remove deprecated kernel configuration [Alex Gonzalez]
> * kernel-balena: add nfsd kernel setting [Alex Gonzalez]
> 

</details>

# v5.1.46
## (2024-03-02)


<details>
<summary> Update layers/meta-balena to 548477f18ea46d404e44121c9ccb399f40ccabd3 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.46
> ### (2024-03-02)
> 
> * resin_update_state_probe: ignore RAID members when looking for root [Michal Toman]
> 
> ## meta-balena-5.1.45
> ### (2024-02-29)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 2b34fec [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.63
>> #### (2024-02-27)
>> 
>> * Update core/contracts digest to f3ba2ee [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.44
> ### (2024-02-29)
> 
> * resin-init-flasher: Allow building images for non-flasher devices that have internal storage [Alexandru]
> 

</details>

# v5.1.43+rev1
## (2024-02-29)

* Update layers/meta-openembedded to fda737ec0cc1d2a5217548a560074a8e4d5ec580 [Self-hosted Renovate Bot]

# v5.1.43
## (2024-02-28)


<details>
<summary> Update layers/meta-balena to 87036c0cd6a4e23b55300c64f62158328e0eb779 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.43
> ### (2024-02-28)
> 
> * Start os-config service after extracting CA [jaomaloy]
> 

</details>

# v5.1.42+rev1
## (2024-02-28)


<details>
<summary> Update contracts to f3ba2eee92e77c5a595bf22ffbeaa9164683ff1b [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.95
> ### (2024-02-26)
> 
> * sw.os+hw.device-type: Update Jetson Orin repositories [Alexandru Costache]
> * jetson-orin-nx-seeed-j4012: Add ubuntu and debian distro tpl files [Alexandru Costache]
> 

</details>

# v5.1.42
## (2024-02-28)


<details>
<summary> Update layers/meta-balena to 086ba32588bb45247bc4785eafcb6540115bbf2e [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.42
> ### (2024-02-28)
> 
> 
> <details>
> <summary> Update balena-supervisor to v16 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-16.1.0
>> #### (2024-02-27)
>> 
>> * Add support for repeated overlays [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.0.4
>> #### (2024-02-27)
>> 
>> * Fix support for rsync deltas [Felipe Lalanne]
>> 
>> ### balena-supervisor-16.0.3
>> #### (2024-02-21)
>> 
>> * Patch default dtparam handling in config.txt [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.0.2
>> #### (2024-02-17)
>> 
>> * Patch config.txt backend to return array configs correctly [Christina Ying Wang]
>> 
>> ### balena-supervisor-16.0.1
>> #### (2024-02-12)
>> 
>> * Update balena-io/deploy-to-balena-action to v2.0.27 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-16.0.0
>> #### (2024-02-08)
>> 
>> * Add special case for base DTO params on RPI config [Felipe Lalanne]
>> * Fix processing of dtoverlay/dtparams on config.txt [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.41
> ### (2024-02-27)
> 
> * tests: hup: use secondary antenna for revpi4 [rcooke-warwick]
> * tests: cloud : use secondary antenna for revpi4 [rcooke-warwick]
> * tests: os: use secondary antenna for revpi4 [rcooke-warwick]
> 
> ## meta-balena-5.1.40
> ### (2024-02-26)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to d71ce8f [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.62
>> #### (2024-02-26)
>> 
>> * ad extra autokit setup information, and basic troubleshooting [rcooke-warwick]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.39
> ### (2024-02-26)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to ef8cbac [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.61
>> #### (2024-02-26)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.60
>> #### (2024-02-26)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.38
> ### (2024-02-23)
> 
> * balena-rollback: adapt to secure boot support [Alex Gonzalez]
> * hostapp-update-hooks: Adapt resin-uboot hook to secure boot [Alex Gonzalez]
> * classes: u-boot: use global secure boot kernel command line instead of hardcoding [Alex Gonzalez]
> * grub: use global secure boot kernel command line instead of hardcoding [Alex Gonzalez]
> * conf: distro: define kernel command line for secure boot [Alex Gonzalez]
> * resindataexpander: encrypted partitions will auto-expand on unlock [Alex Gonzalez]
> * initrdscripts: migrate: replace hardcoded kernel image names [Alex Gonzalez]
> * resin-mounts: generalize secure boot mounts [Alex Gonzalez]
> * initrdscripts: abroot: Use the global label for non-encrypted boot partitions [Alex Gonzalez]
> * initrdscripts: allow for cryptsetup to support different secure boot implementations [Alex Gonzalez]
> * os-helpers-fs: add shared wait4udev function [Alex Gonzalez]
> * balena-image-flasher: fix appended variable with a leading space [Alex Gonzalez]
> * balena-config-vars: customize for secure boot support [Alex Gonzalez]
> * os-helpers: add dummy os-helpers-sb [Alex Gonzalez]
> * resin-init-flasher: allow flasher image use in devices without internal storage [Alex Gonzalez]
> * resin-init-flasher: flag non-encrypted boot partition as bootable [Alex Gonzalez]
> * resin-init-flasher: replace hardcoded kernel image names [Alex Gonzalez]
> * resin-init-flasher: split secureboot and disk encryption interfaces [Alex Gonzalez]
> * distro: balena-os: define the boot labels as global [Alex Gonzalez]
> * distro: balena-os: Specify full GO version [Alex Gonzalez]
> 

</details>

# v5.1.37+rev1
## (2024-02-23)


<details>
<summary> Update contracts to 0c54ce2d25baac5485f3828dbfed58c33f881256 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.94
> ### (2024-02-14)
> 
> * odyssey-x86: Update icon to latest revision [Alexandru Costache]
> 

</details>

# v5.1.37
## (2024-02-23)


<details>
<summary> Update layers/meta-balena to bf4ec98227e4cce4c22ff3d7037bdcd78ffdd9ec [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.37
> ### (2024-02-22)
> 
> * tests/device-tree: Minor spelling fixes [Alexandru]
> * test/device-tree: Send vcdbg to DUT [Alexandru Costache]
> * patch: Add vcdbg binary to tests [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-5.1.36
> ### (2024-02-21)
> 
> * tests: hup: test breadcrumbs after rollback services [Joseph Kogut]
> 

</details>

# v5.1.35
## (2024-02-19)


<details>
<summary> Update layers/meta-balena to a662615594a604d6f84b8fd47a904a2b1d5be9da [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.35
> ### (2024-02-19)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 95a9d72 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.59
>> #### (2024-02-19)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.58
>> #### (2024-02-14)
>> 
>> * Update core/contracts digest to 0c54ce2 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.34
> ### (2024-02-14)
> 
> * resin-init-flasher: add jq dependency [Alex Gonzalez]
> 
> ## meta-balena-5.1.33
> ### (2024-02-14)
> 
> * tests: cloud: if no existing release, create generic fleet [rcooke-warwick]
> 
> ## meta-balena-5.1.32
> ### (2024-02-13)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4b9de7e [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.57
>> #### (2024-02-13)
>> 
>> * patch: Authenticate the validator before validation [Vipul Gupta (@vipulgupta2048)]
>> 
> 
> </details>
> 
> 

</details>

# v5.1.31+rev1
## (2024-02-13)


<details>
<summary> Update balena-yocto-scripts to 0cb57aede8dea798c14ddfc6546525b920504970 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.21.3
> ### (2024-02-11)
> 
> * Enable S3 Server Side Encryption flags [Kyle Harding]
> 

</details>

# v5.1.31
## (2024-02-13)


<details>
<summary> Update layers/meta-balena to 71c5240fd2c9d26e7773c1ed4b3dc67f7fa4f9c7 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.31
> ### (2024-02-13)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 00ee51c [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.56
>> #### (2024-02-12)
>> 
>> * Update balena-os/leviathan-worker to v2.9.36 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.55
>> #### (2024-02-12)
>> 
>> * Update balena-os/leviathan-worker to v2.9.35 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v5.1.30
## (2024-02-13)


<details>
<summary> Update layers/meta-balena to c9e64a42b8de857356e587b551fc25e83df441a1 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.30
> ### (2024-02-12)
> 
> * balena-image-bootloader-initramfs.bb: Add fsck module [Florin Sarbu]
> 
> ## meta-balena-5.1.29
> ### (2024-02-12)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to f6a3391 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.54
>> #### (2024-02-12)
>> 
>> * Update core/contracts digest to 4f7dba1 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.53
>> #### (2024-02-12)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.52
>> #### (2024-02-08)
>> 
>> * Update balena-os/leviathan-worker to v2.9.34 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.51
>> #### (2024-02-06)
>> 
>> * Update balena-os/leviathan-worker to v2.9.33 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.50
>> #### (2024-02-06)
>> 
>> * patch: Add config.js validator [Vipul Gupta (@vipulgupta2048)]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.28
> ### (2024-02-11)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.43 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.43
>> #### (2024-02-06)
>> 
>> * Update runc component to v1.1.12 from balena-runc repo [Ken Bannister]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.27
> ### (2024-02-09)
> 
> * patch: upgrade recipes/devtools/go to 1.17.13 [JOASSART Edwin]
> * patch: removes recipes/devtools/go to 1.16 [JOASSART Edwin]
> 

</details>

# v5.1.26+rev2
## (2024-02-09)


<details>
<summary> Update contracts to 4f7dba1c6408a17c5a07e353443b068410fd8aa2 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.93
> ### (2024-02-08)
> 
> * hw.device-type: Add Kontron i.MX8M Mini device [joris-bright]
> 

</details>

# v5.1.26+rev1
## (2024-02-08)

* Update layers/meta-openembedded to 8609de00952d65bb813a48c535c937324efeb18a [Self-hosted Renovate Bot]

# v5.1.26
## (2024-02-08)


<details>
<summary> Update layers/meta-balena to cde215eca198fddfd900cf481ed5cc3f26d901ab [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.26
> ### (2024-02-06)
> 
> 
> <details>
> <summary> Update balena-supervisor to v15.3.1 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-15.3.1
>> #### (2024-02-01)
>> 
>> * Respect update strategies app-wide instead of at the service level [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.25
> ### (2024-02-06)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to a708a7f [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.49
>> #### (2024-02-05)
>> 
>> * Update actions/upload-artifact digest to 5d5d22a [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v5.1.24+rev2
## (2024-02-08)


<details>
<summary> Update balena-yocto-scripts to 6ccd3b1013b6d25ea9990a07a06bee864fe0a172 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.21.2
> ### (2024-02-08)
> 
> * automation/include: Pass helper image version [Florin Sarbu]
> 
> ## balena-yocto-scripts-1.21.1
> ### (2024-02-07)
> 
> * balena-deploy: Remove docker.io when pulling image [Alexandru]
> 

</details>

# v5.1.24+rev1
## (2024-02-06)

* Update layers/meta-openembedded to ce9c0d76171ce9d07e4bcb702b750416b265562a [Self-hosted Renovate Bot]

# v5.1.24
## (2024-02-06)


<details>
<summary> Update layers/meta-balena to e3519f1960bc68e72abf3ec052564cbf5878629f [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.24
> ### (2024-02-05)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 57ba19b [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.48
>> #### (2024-02-05)
>> 
>> * Update balena-os/leviathan-worker to v2.9.32 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.47
>> #### (2024-02-05)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v5.1.23
## (2024-02-05)


<details>
<summary> Update layers/meta-balena to aa6c72f952fa9f9a7428e0bf445b98a5023f8a60 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.23
> ### (2024-02-05)
> 
> * tests: cloud: disable dut internet after flashing [rcooke-warwick]
> 

</details>

# v5.1.22+rev1
## (2024-02-03)


<details>
<summary> Update balena-yocto-scripts to 0ba4bf5f5c4597b21628dfb6206304d1f889468f [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.21.0
> ### (2024-02-02)
> 
> * Return image id after pulling helper images [Kyle Harding]
> * Build and publish helper images with Flowzone [Kyle Harding]
> 
> ## balena-yocto-scripts-1.20.0
> ### (2024-02-02)
> 
> * Remove unused block-build functions [Kyle Harding]
> 

</details>

# v5.1.22
## (2024-02-03)


<details>
<summary> Update layers/meta-balena to 2ba79c7ce73fde702831a041729da21bdff65627 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.22
> ### (2024-02-02)
> 
> * balena-rollback/rollback-health: Allow old OS hooks to access efivars [Alexandru Costache]
> 

</details>

# v5.1.21+rev1
## (2024-02-02)


<details>
<summary> Update contracts to 75a97647a44cfe534f93926ab039afca6570cb86 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.92
> ### (2024-02-01)
> 
> * hw.device-type: Add phyboard-lyra-am62xx-2 device [Atanas Bunchev]
> 
> ## contracts-2.0.91
> ### (2024-02-01)
> 
> * Remove generic-amd64-fde device type [Michal Toman]
> 

</details>

# v5.1.21
## (2024-02-02)


<details>
<summary> Update layers/meta-balena to 282df4bf06581eb6224ecd0eadfc53c0ec078907 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.21
> ### (2024-02-01)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to dd2285a [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.46
>> #### (2024-02-01)
>> 
>> * Update core/contracts digest to 75a9764 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.45
>> #### (2024-02-01)
>> 
>> * Update core/contracts digest to 8dfe06b [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.44
>> #### (Invalid date)
>> 
>> * Update balena-os/leviathan-worker to v2.9.30 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.43
>> #### (2024-01-29)
>> 
>> * Update balena-os/leviathan-worker to v2.9.29 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v5.1.20
## (2024-02-01)


<details>
<summary> Update layers/meta-balena to cb6fcbc870bbb5c3a39a36647fb3c91747718a93 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.20
> ### (2024-02-01)
> 
> 
> <details>
> <summary> Update balena-supervisor to v15.3.0 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-15.3.0
>> #### (2024-01-26)
>> 
>> * Pin docker version to v24 for tests [Felipe Lalanne]
>> * Fix docker utils tests for docker v25 [Felipe Lalanne]
>> * Enable nodemon when using test:env [Felipe Lalanne]
>> * Improve test:compose and test:env commands [Felipe Lalanne]
>> * Add prettierrc for editor compatibility [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v5.1.19
## (2024-02-01)


<details>
<summary> Update layers/meta-balena to 03a97aa37d6dd74ad0c18e944d7dc6022b5851b1 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.19
> ### (2024-02-01)
> 
> * Add balena bootloader class [Michal Toman]
> * initrdscripts: remove nr_cpus kernel arg before kexec [Michal Toman]
> 
> ## meta-balena-5.1.18
> ### (2024-01-29)
> 
> * classes: kernel-balena: expose watchdog in sysfs [Alex Gonzalez]
> 
> ## meta-balena-5.1.17
> ### (2024-01-29)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 01e65ec [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.42
>> #### (2024-01-29)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.16
> ### (2024-01-27)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 7c94243 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.41
>> #### (2024-01-26)
>> 
>> * Update balena-os/leviathan-worker to v2.9.28 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.15
> ### (2024-01-26)
> 
> * networkmanager: make FORWARD rules for shared interfaces last in chain [Michal Toman]
> 

</details>

# v5.1.14
## (2024-01-24)


<details>
<summary> Update layers/meta-balena to 2868aa1385bcbf6fe885e76872c2015de209d710 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.14
> ### (2024-01-24)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to e618772 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.40
>> #### (2024-01-23)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.39
>> #### (2024-01-23)
>> 
>> * Update actions/upload-artifact digest to 26f96df [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.13
> ### (2024-01-23)
> 
> * Start extract-balena-ca before os-config update [jaomaloy]
> 

</details>

# v5.1.12+rev1
## (2024-01-19)

* Update layers/meta-openembedded to 730e44900a0a86265bad93a16b5a5ff344a07266 [Self-hosted Renovate Bot]

# v5.1.12
## (2024-01-19)


<details>
<summary> Update layers/meta-balena to 5da94ac4606e72b1499ae2398515e7463f977870 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.12
> ### (2024-01-19)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 6be4049 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.38
>> #### (2024-01-18)
>> 
>> * Update actions/upload-artifact digest to 694cdab [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.37
>> #### (2024-01-15)
>> 
>> * Update actions/upload-artifact digest to 1eb3cb2 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.36
>> #### (2024-01-15)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.11
> ### (2024-01-18)
> 
> * kernel-balena: Only sign initramfs for EFI machines [Alex Gonzalez]
> * balena-image: Add TPM tools conditionally on tpm machine feature [Alex Gonzalez]
> * initrdscripts: Add TPM/EFI tools conditionally on tpm machine feature [Alex Gonzalez]
> * os-helpers: rename os-helpers-secureboot to os-helpers-efi [Alex Gonzalez]
> * image-balena: extract hup boot partition checks into a function [Alex Gonzalez]
> * balena-keys: Distinguish EFI devices [Alex Gonzalez]
> * balena-image-flasher: only add grub configuration for EFI devices [Alex Gonzalez]
> * balena-image: only add grub configuration for EFI machines [Alex Gonzalez]
> 

</details>

# v5.1.10
## (2024-01-12)


<details>
<summary> Update layers/meta-balena to d4e80942c09f500b3f6272395b29f8b13faa9253 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.10
> ### (2024-01-12)
> 
> * tests/bluetooth: Leave Autokit host discoverable on BT for a longer period of time [Alexandru Costache]
> 

</details>

# v5.1.9+rev2
## (2024-01-12)


<details>
<summary> Update contracts to 14a10d925b56660c59471447ca74ae324da68f79 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.90
> ### (2024-01-10)
> 
> * hw.device-type: Update svg icon for seeed-j4012 [Alexandru Costache]
> 
> ## contracts-2.0.89
> ### (2024-01-05)
> 
> * hw.device-type: Fix hyperlinks in provisioning instructions [Alexandru Costache]
> 
> ## contracts-2.0.88
> ### (2024-01-03)
> 
> * jetson-orin-nx-seeed-j4012: Add Seeed J4012 device-type [Alexandru Costache]
> 
> ## contracts-2.0.87
> ### (2023-12-29)
> 
> * hw.device-type: Fix device type is_private flag for imx8mp-var-dart [Florin Sarbu]
> 
> ## contracts-2.0.86
> ### (2023-12-28)
> 
> * hw.device-type: Add Variscite DART-MX8M-PLUS [Florin Sarbu]
> 
> ## contracts-2.0.85
> ### (2023-12-21)
> 
> * patch: Remove wiki link reference to flash Tinker Board [Vipul Gupta (@vipulgupta2048)]
> 

</details>

# v5.1.9+rev1
## (2024-01-12)


<details>
<summary> Update balena-yocto-scripts to 0008306e565a95aa51d04a8a0fcc318df3df59a2 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.41
> ### (2023-12-22)
> 
> * automation/balena-deploy: Pin to known working version of balena-img [Alexandru Costache]
> 

</details>

# v5.1.9
## (2024-01-12)


<details>
<summary> Update layers/meta-balena to 7322b033dd6efde288f564e657df0f1c1f217b7e [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.1.9
> ### (2024-01-11)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 0210c02 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.35
>> #### (2024-01-11)
>> 
>> * change to ssh tunnel [rcooke-warwick]
>> 
>> ### leviathan-2.29.34
>> #### (2024-01-10)
>> 
>> * Update core/contracts digest to 14a10d9 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.8
> ### (2024-01-09)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to dbcacdb [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.33
>> #### (2024-01-09)
>> 
>> * timeout netcat process [rcooke-warwick]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.7
> ### (2024-01-09)
> 
> 
> <details>
> <summary> Update balena-supervisor to v15.2.0 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-15.2.0
>> #### (2024-01-08)
>> 
>> * Try MDNS lookup only if regular DNS lookup fails [Felipe Lalanne]
>> * Refactor mdns lookup code in app entry [Felipe Lalanne]
>> 
>> ### balena-supervisor-15.1.1
>> #### (2024-01-02)
>> 
>> * docs: api: start-service: specify this endpoint affects the device [Alex Gonzalez]
>> 
>> ### balena-supervisor-15.1.0
>> #### (2023-11-22)
>> 
>> * Force remove container if updateMetadata fails [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.6
> ### (2024-01-08)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 5163c31 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.32
>> #### (2024-01-08)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.31
>> #### (2024-01-05)
>> 
>> * Update core/contracts digest to b469f31 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.5
> ### (2024-01-01)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 70db044 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.30
>> #### (2024-01-01)
>> 
>> * Update core/contracts digest to dd3614e [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.29
>> #### (2024-01-01)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.4
> ### (2023-12-25)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 5068028 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.28
>> #### (2023-12-25)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.3
> ### (2023-12-22)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 57546f9 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.27
>> #### (2023-12-22)
>> 
>> * Update balena-os/leviathan-worker to v2.9.27 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.26
>> #### (2023-12-21)
>> 
>> * Update core/contracts digest to 31188f5 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.25
>> #### (2023-12-18)
>> 
>> * Update actions/upload-artifact action to v4 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.24
>> #### (2023-12-18)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.23
>> #### (2023-12-13)
>> 
>> * Update core/contracts digest to 591fda9 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.2
> ### (2023-12-21)
> 
> * balena-config-vars: increase config.json parsing resilience [Alex Gonzalez]
> 
> ## meta-balena-5.1.1
> ### (2023-12-20)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.42 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.42
>> #### (2023-12-19)
>> 
>> * Update actions/upload-artifact to v4 and generate unique artifacts [Kyle Harding]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.1.0
> ### (2023-12-19)
> 
> * migrate: check for mount point before umounting [Alex Gonzalez]
> * initrdscripts: move mounting of log mounts to finish module [Alex Gonzalez]
> 

</details>

# v5.0.11
## (2023-12-14)


<details>
<summary> Update layers/meta-balena to 6a73c51909f49e11abbce78ba645eb80d91d4bba [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.0.11
> ### (2023-12-14)
> 
> * update-balena-supervisor: fix supervisor.conf when image already downloaded [Alex Gonzalez]
> 

</details>

# v5.0.10
## (2023-12-14)


<details>
<summary> Update layers/meta-balena to 3f7d62c3108cf8852fc22f67fd2ed910ef12ed19 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.0.10
> ### (2023-12-13)
> 
> * hostapp-update-hooks: add debug mode [Alex Gonzalez]
> 

</details>

# v5.0.9+rev2
## (2023-12-14)

* Update layers/meta-openembedded to 402affcc073db39f782c1ebfd718edd5f11eed4c [Self-hosted Renovate Bot]

# v5.0.9+rev1
## (2023-12-13)


<details>
<summary> Update contracts to 591fda9174610519f89842e651f3186eac8862eb [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.84
> ### (2023-12-13)
> 
> * iot-gate-imx8plus: Update flashing instructions and name [Alexandru Costache]
> 

</details>

# v5.0.9
## (2023-12-13)


<details>
<summary> Update layers/meta-balena to 77ede04d006fc181647691958da41161e4f8402e [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.0.9
> ### (2023-12-12)
> 
> * timesync-https: increase default connection max time to 10s [Alex Gonzalez]
> 

</details>

# v5.0.8+rev1
## (2023-12-11)

* Update layers/meta-openembedded to 8a75c61cce2aa1d6e5a3597ab8fc5a7e6aeae1e4 [Self-hosted Renovate Bot]

# v5.0.8
## (2023-12-11)


<details>
<summary> Update layers/meta-balena to e7a8680cc8db8bd7529ed389dd59999a1492c1aa [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.0.8
> ### (2023-12-11)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c681ee1 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.22
>> #### (2023-12-11)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.21
>> #### (2023-12-04)
>> 
>> * Update balena-os/leviathan-worker to v2.9.26 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.20
>> #### (2023-12-04)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.0.7
> ### (2023-12-06)
> 
> * Update actions/setup-python action to v5 [Self-hosted Renovate Bot]
> 
> ## meta-balena-5.0.6
> ### (2023-12-05)
> 
> * os-helpers-logging: replace broken container check [Alex Gonzalez]
> 
> ## meta-balena-5.0.5
> ### (2023-12-02)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to eaf8774 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.19
>> #### (2023-12-01)
>> 
>> * add jetson-agx-orin-devkit resin-boot index [rcooke-warwick]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.0.4
> ### (2023-12-01)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.41 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.41
>> #### (2023-12-01)
>> 
>> * Simplified development doc 'Build and run' instructions [Ken Bannister]
>> 
> 
> </details>
> 
> 
> ## meta-balena-5.0.3
> ### (Invalid date)
> 
> 
> <details>
> <summary> Update balena-supervisor to v15.0.4 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-15.0.4
>> #### (2023-11-22)
>> 
>> * Only build sqlite3 from source [Felipe Lalanne]
>> * Update @balena/systemd to 0.5.0 [Christina Ying Wang]
>> 
>> ### balena-supervisor-15.0.3
>> #### (2023-11-22)
>> 
>> * Cache last reported current state to /mnt/root/tmp [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v5.0.2
## (2023-12-01)


<details>
<summary> Update layers/meta-balena to 4e89f786a171b42546c254557c5f1283c71e9503 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.0.2
> ### (Invalid date)
> 
> * balena-rollback: If applicable, run device specific healthchecks [Alexandru Costache]
> 

</details>

# v5.0.1
## (2023-11-29)


<details>
<summary> Update layers/meta-balena to 0fed99ef0c338962d463b38eb58cd64cdf5804ae [Self-hosted Renovate Bot] </summary>

> ## meta-balena-5.0.1
> ### (2023-11-29)
> 
> * Make Engine healthcheck performance test aware of device type [Leandro Motta Barros]
> 
> ## meta-balena-5.0.0
> ### (2023-11-28)
> 
> 
> <details>
> <summary> Update balena-supervisor to v15 [Felipe Lalanne] </summary>
> 
>> ### balena-supervisor-15.0.1
>> #### (2023-10-25)
>> 
>> * Expose ports from port mappings on services [Felipe Lalanne]
>> 
>> ### balena-supervisor-15.0.0
>> #### (2023-10-23)
>> 
>> * Ignore `expose` service compose configuration [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.13.14
>> #### (2023-10-23)
>> 
>> * Add note regading API jitter on target state poll [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-4.1.11
> ### (2023-11-27)
> 
> * tests: os: safe-reboot: wait for SV to start [rcooke-warwick]
> 

</details>

# v4.1.10
## (2023-11-27)


<details>
<summary> Update layers/meta-balena to 06288522295690b4722b094098433e5d3cbbd50a [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.1.10
> ### (2023-11-27)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c8d2f66 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.18
>> #### (2023-11-27)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.17
>> #### (2023-11-24)
>> 
>> * Update core/contracts digest to 9a88055 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v4.1.9+rev1
## (2023-11-25)


<details>
<summary> Update balena-yocto-scripts to 84d8d394f158be4490628d7ca65a50e90667fa4b [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.40
> ### (2023-11-13)
> 
> * Dockerfiles: update balenaCLI version to 17.2.2 [Alex Gonzalez]
> * balena-deploy-block.sh: deploy licenses and changelog as release assets [Alex Gonzalez]
> * balena-deploy: Add changelog to deployed artifacts [Alex Gonzalez]
> * balena-api: add release assets helper functions [Alex Gonzalez]
> 

</details>

# v4.1.9
## (2023-11-24)


<details>
<summary> Update layers/meta-balena to ea2f9c49095dcc6cfb2ad7289780a7b84f32d031 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.1.9
> ### (2023-11-24)
> 
> * tests: allow for multiple worker fleets [rcooke-warwick]
> 
> ## meta-balena-4.1.8
> ### (2023-11-22)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 935f8ef [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.16
>> #### (2023-11-22)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.15
>> #### (2023-11-22)
>> 
>> * Update core/contracts digest to c45079c [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-4.1.7
> ### (2023-11-17)
> 
> * meta-balena-common: Move code from meta-balena-kirkstone [Florin Sarbu]
> 
> ## meta-balena-4.1.6
> ### (2023-11-17)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 30c115d [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.14
>> #### (2023-11-15)
>> 
>> * patch: Add support for local autokit support [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.29.13
>> #### (2023-11-13)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.12
>> #### (2023-11-13)
>> 
>> * Update balena-os/leviathan-worker to v2.9.25 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.11
>> #### (2023-11-13)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v4.1.5+rev3
## (2023-11-24)


<details>
<summary> Update contracts to 9a8805526c0fbe4aa1477f32b23c3d0e3647792a [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.83
> ### (2023-11-24)
> 
> * revpi-connect-4: Added contract files for revpi-connect-4 [Waqar Rashid]
> 

</details>

# v4.1.5+rev2
## (2023-11-23)

* recipes-connectivity: Remove ModemManager and related Yocto recipes [Alexandru Costache]

# v4.1.5+rev1
## (2023-11-22)


<details>
<summary> Update contracts to c45079c380048f9f65967a68cf30f1654195384f [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.82
> ### (2023-11-22)
> 
> * lcbzu9: boot from internal storage [Francois Loubser]
> 

</details>

# v4.1.5
## (2023-11-10)


<details>
<summary> Update layers/meta-balena to 53a1e875f6a48f891d26b5edb9295fc6486ab4e8 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.1.5
> ### (2023-11-10)
> 
> * update-balena-supervisor: ensure target supervisor is running [Alex Gonzalez]
> * update-balena-supervisor: use os-helpers logging [Alex Gonzalez]
> * hostapp-update: surface logs to journal [Alex Gonzalez]
> * hostapp-update-hooks: surface logs to journal [Alex Gonzalez]
> * os-helpers-logging: skip logging to journal from a container [Alex Gonzalez]
> 

</details>

# v4.1.4
## (2023-11-10)


<details>
<summary> Update layers/meta-balena to 96b949b1282438824db7b960413407401a8512ea [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.1.4
> ### (2023-11-10)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to af50e8d [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.10
>> #### (2023-11-08)
>> 
>> * core: remove request timeout on flashing [rcooke-warwick]
>> 
> 
> </details>
> 
> 

</details>

# v4.1.3+rev2
## (2023-11-08)


<details>
<summary> Update contracts to 109179385bb4b862cd7572be14d4c5edddbd93c9 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.81
> ### (2023-10-26)
> 
> * hw.device-type: Add imx8mm-lpddr4-evk device [Alex J Lennon]
> 

</details>

# v4.1.3+rev1
## (2023-11-08)

* Update layers/meta-openembedded to 7da6cb848bc42b3e6bd5d2b37b52ba75510a6ca0 [Self-hosted Renovate Bot]

# v4.1.3
## (2023-11-06)


<details>
<summary> Update layers/meta-balena to 6fcf0103c06b9a20d5fbc06e1433cce71145bb2f [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.1.3
> ### (2023-11-06)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 2a64939 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.9
>> #### (2023-11-06)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.8
>> #### (Invalid date)
>> 
>> * patch: Update Learn More docs content [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.29.7
>> #### (Invalid date)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.6
>> #### (2023-10-26)
>> 
>> * Update core/contracts digest to 1091793 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-4.1.2
> ### (2023-11-01)
> 
> * flasher: remove user mode check after programming keys [Joseph Kogut]
> * initrdscripts: unlock LUKS partitions only in user mode [Joseph Kogut]
> * os-helpers: add secure boot helpers [Joseph Kogut]
> 
> ## meta-balena-4.1.1
> ### (2023-10-25)
> 
> * plymouth: Remove --retain-splash flag from plymouth quit [Kyle Harding]
> 
> ## meta-balena-4.1.0
> ### (2023-10-25)
> 
> * tests: add safe reboot checks [Alex Gonzalez]
> * hostapp-update: move lock checking to helper function [Alex Gonzalez]
> * os-helpers-logging: output script logging to journald [Alex Gonzalez]
> * os-helpers: add safe_reboot function [Alex Gonzalez]
> 
> ## meta-balena-4.0.31
> ### (2023-10-24)
> 
> * Revert "kernel-balena: Remove apparmor support" [Alex Gonzalez]
> 

</details>

# v4.0.30
## (2023-10-24)


<details>
<summary> Update layers/meta-balena to ff47baf219489312903ecbfe52f6f16a2cb284bb [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.30
> ### (2023-10-23)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 5a3ce72 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.5
>> #### (2023-10-23)
>> 
>> * Update Lock file maintenance [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-4.0.29
> ### (2023-10-23)
> 
> * resin-device-progress: Add status code check and error reporting [Alex Gonzalez]
> 

</details>

# v4.0.28+rev1
## (2023-10-22)

* Update layers/meta-openembedded to 79a6f60dabad9e5b0e041efa91379447ef030482 [Self-hosted Renovate Bot]

# v4.0.28
## (2023-10-21)


<details>
<summary> Update layers/meta-balena to caa8a7842e0680a4f3a2a51d6b81017ff08fb390 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.28
> ### (2023-10-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to cd38f4a [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.4
>> #### (2023-10-20)
>> 
>> * Update core/contracts digest to 42e712d [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.3
>> #### (2023-10-19)
>> 
>> * Update core/contracts digest to 2d44c9c [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.2
>> #### (2023-10-19)
>> 
>> * Update actions/checkout digest to b4ffde6 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.29.1
>> #### (2023-10-19)
>> 
>> * Update core/contracts digest to 97f176d [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v4.0.27+rev3
## (2023-10-20)


<details>
<summary> Update balena-yocto-scripts to 39430b27390c28c4b055fb8711005600112a6951 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.39
> ### (2023-10-20)
> 
> * Dockerfile_yocto-build-env: Install rsync and uudecode host dependencies [Alexandru Costache]
> 

</details>

# v4.0.27+rev2
## (2023-10-20)


<details>
<summary> Update contracts to 42e712dfe54929870e1ef51fc95cff10f760ab08 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.80
> ### (2023-10-20)
> 
> * hw.device-type: Modify bluechiptechnology-tm3 [crichardson]
> 
> ## contracts-2.0.79
> ### (2023-10-19)
> 
> * device: Add Compulab UCM-iMX93 [Alexandru Costache]
> 

</details>

# v4.0.27+rev1
## (2023-10-19)


<details>
<summary> Update contracts to 97f176d005a5d91542ac4278ce7dc8eb52dd3e46 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.78
> ### (2023-10-19)
> 
> * hw.device-type: Modify bluechiptechnology-tm3 [crichardson]
> 

</details>

# v4.0.27
## (2023-10-18)


<details>
<summary> Update layers/meta-balena to 2afcf8f6657947fea0ddc5a34fc7c8773b1cfb24 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.27
> ### (2023-10-18)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.13.13 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.13.13
>> #### (2023-10-16)
>> 
>> * Switch some _.includes usage to native versions [Pagan Gazzard]
>> * Switch _.assign usage to native versions [Pagan Gazzard]
>> * Switch _.isNaN usage to native versions [Pagan Gazzard]
>> * Switch _.isFunction usage to native versions [Pagan Gazzard]
>> * Switch _.isUndefined usage to native versions [Pagan Gazzard]
>> * Switch _.isNull usage to native versions [Pagan Gazzard]
>> * Switch _.isNumber usage to native versions [Pagan Gazzard]
>> * Switch _.isArray usage to native versions [Pagan Gazzard]
>> * Switch _.isString usage to native versions [Pagan Gazzard]
>> 
>> ### balena-supervisor-14.13.12
>> #### (2023-10-16)
>> 
>> * Revert "Do not expose ports from image if service network mode" [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.13.11
>> #### (2023-10-16)
>> 
>> * Fix husky config for automatic linting on commit [Pagan Gazzard]
>> 
>> ### balena-supervisor-14.13.10
>> #### (2023-10-16)
>> 
>> * Convert multiple bluebird uses to native promises [Pagan Gazzard]
>> 
>> ### balena-supervisor-14.13.9
>> #### (2023-10-16)
>> 
>> * Do not expose ports from image if service network mode [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.13.8
>> #### (2023-10-12)
>> 
>> * Move mdns-resolver to devDependencies [Felipe Lalanne]
>> * Move got to devDependencies [Felipe Lalanne]
>> * Move semver to dev-dependencies [Felipe Lalanne]
>> * Move happy-eyeballs to dev-dependencies [Felipe Lalanne]
>> * Move systeminformation to devDependencies [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.13.7
>> #### (2023-10-12)
>> 
>> * Use mutation for adding service/image ids to logs to reduce allocations [Pagan Gazzard]
>> * Keep the container lock for the entire duration of attaching logs [Pagan Gazzard]
>> * Remove unnecessary async on handling journald stderr entries [Pagan Gazzard]
>> * Avoid unnecessary work in systemd log row handling for invalid logs [Pagan Gazzard]
>> 
>> ### balena-supervisor-14.13.6
>> #### (2023-10-11)
>> 
>> * Remove unused docker logs logging code [Pagan Gazzard]
>> 
>> ### balena-supervisor-14.13.5
>> #### (2023-10-10)
>> 
>> * Revert os-release path to /mnt/root [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v4.0.26
## (2023-10-17)


<details>
<summary> Update layers/meta-balena to b4ba19cb95af296ddb8a4c9998cc741ec9562659 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.26
> ### (2023-10-17)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 62974d9 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.29.0
>> #### (2023-10-16)
>> 
>> * minor: Add Zip Compression support [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.28.35
>> #### (2023-10-16)
>> 
>> * client: enable searching multiple apps for worker [rcooke-warwick]
>> 
>> ### leviathan-2.28.34
>> #### (2023-10-13)
>> 
>> * Update core/contracts digest to a06c0cc [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.33
>> #### (2023-10-13)
>> 
>> * Update balena-os/leviathan-worker to v2.9.24 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.32
>> #### (2023-10-02)
>> 
>> * Update core/contracts digest to d68265e [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v4.0.25
## (2023-10-12)


<details>
<summary> Update layers/meta-balena to 4b47f04ece3742de572dd04180e1e30744ed3980 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.25
> ### (2023-10-11)
> 
> * Update Pin dependencies [Self-hosted Renovate Bot]
> 

</details>

# v4.0.24
## (2023-10-11)


<details>
<summary> Update layers/meta-balena to f98f94b3181bfd112b2b88287ae29b134bb4c1ab [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.24
> ### (2023-10-11)
> 
> * classes: image_types_balena: do not hardcode path to data image [Alex Gonzalez]
> 

</details>

# v4.0.23
## (2023-10-11)


<details>
<summary> Update layers/meta-balena to 2a57fb406f8ddf36f1e907c1b7c236fed64574be [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.23
> ### (2023-10-10)
> 
> * os-helpers-fs: fix returning multiple matching devices [Joseph Kogut]
> 

</details>

# v4.0.22+rev2
## (2023-10-11)


<details>
<summary> Update balena-yocto-scripts to c9f72aa9d032ab2281b918dab5970f18568a7644 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.38
> ### (2023-10-11)
> 
> * README.md ChangeType is needed for PR so add to README example [Alex J Lennon]
> 

</details>

# v4.0.22+rev1
## (2023-10-10)


<details>
<summary> Update balena-yocto-scripts to 37a4aa0421848226b41dda508e5fc05fdcc01389 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.37
> ### (2023-10-10)
> 
> * Dockerfile_yocto-build-env: Add screen [Alex J Lennon]
> 
> ## balena-yocto-scripts-1.19.36
> ### (2023-10-10)
> 
> * flowzone: allow external contributions [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.19.35
> ### (2023-09-28)
> 
> * balena-deploy: fail if device type not found [rcooke-warwick]
> * balena-api: Dont assume private if can't get DT [rcooke-warwick]
> 

</details>

# v4.0.22
## (2023-10-10)


<details>
<summary> Update layers/meta-balena to 010ff351b1875554aa86fbaa4f1ac5b8f865cc7f [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.22
> ### (2023-10-09)
> 
> * Update tibdex/github-app-token action to v2.1.0 [Self-hosted Renovate Bot]
> 

</details>

# v4.0.21+rev1
## (2023-10-10)

* Update balena-os/github-workflows to [Self-hosted Renovate Bot]

# v4.0.21
## (2023-10-09)


<details>
<summary> Update layers/meta-balena to 9fe2ab5faca6323fa188bdc3145511083085ffc9 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.21
> ### (2023-10-09)
> 
> * Update backports with current 2.112.x [BalenaCI github workflow]
> 
> ## meta-balena-4.0.20
> ### (2023-10-05)
> 
> * balena-net-config: Ensure NM dispatcher scripts are executable [Alexandru Costache]
> 
> ## meta-balena-4.0.19
> ### (2023-10-03)
> 
> * flowzone: meta-balena-esr: add weekly run to keep workflow enabled [Alex Gonzalez]
> 
> ## meta-balena-4.0.18
> ### (2023-10-03)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.13.4 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.13.4
>> #### (2023-10-02)
>> 
>> * Add tmpfs for /mnt/root/tmp in test env [Christina Ying Wang]
>> 
>> ### balena-supervisor-14.13.3
>> #### (2023-10-02)
>> 
>> * Use `~=` to specify alpine package versions [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.13.2
>> #### (Invalid date)
>> 
>> * Use native structuredClone instead of _.cloneDeep [Christina Ying Wang]
>> 
>> ### balena-supervisor-14.13.1
>> #### (2023-09-28)
>> 
>> * Update balena-io/deploy-to-balena-action to v1.0.3 [Self-hosted Renovate Bot]
>> 
>> ### balena-supervisor-14.13.0
>> #### (2023-09-28)
>> 
>> * Update runtime-base image to alpine:3.18 [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-4.0.17
> ### (2023-10-02)
> 
> * workflows: Switch to balenaOS ESR [bot] for authentication [Kyle Harding]
> 
> ## meta-balena-4.0.16
> ### (2023-09-28)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 04a53d3 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.31
>> #### (2023-09-28)
>> 
>> * Update core/contracts digest to 27ea28b [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v4.0.15+rev4
## (2023-10-09)


<details>
<summary> Update contracts to a06c0ccb61620b3a805339c523f85f69a780b6a5 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.77
> ### (2023-10-09)
> 
> * hw.device-type: Add bluechiptechnology-tm3 [crichardson]
> 
> ## contracts-2.0.76
> ### (2023-10-02)
> 
> * hw.device-type: Add Eurotec Lowpad lcbzu9 device [Francois Loubser]
> 
> ## contracts-2.0.75
> ### (2023-09-28)
> 
> * raspberrypi5: remove reference to 64bits in display name [Alex Gonzalez]
> 
> ## contracts-2.0.74
> ### (2023-09-28)
> 
> * raspberrypi5: Explicitly flag as public for the switch to apply [Alex Gonzalez]
> 

</details>

# v4.0.15+rev3
## (2023-10-02)

* Update balena-os/github-workflows to v0.0.24 [Self-hosted Renovate Bot]

# v4.0.15+rev2
## (2023-09-30)

* Update layers/meta-openembedded to 9c5541f7e18a1fac3b8dea71e1ebb8398d58e6ff [Self-hosted Renovate Bot]

# v4.0.15+rev1
## (2023-09-28)


<details>
<summary> Update contracts to 27ea28be5e65c06cac559ab5bddeccf77d13830f [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.73
> ### (2023-09-28)
> 
> * raspberrypi5: Add new device type [Florin Sarbu]
> 

</details>

# v4.0.15
## (2023-09-28)


<details>
<summary> Update layers/meta-balena to 44da832b8ba67e5889f8c0d09cea7372ca0b7c09 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.15
> ### (2023-09-27)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to b4e68c8 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.30
>> #### (2023-09-25)
>> 
>> * Update actions/checkout action to v4 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-4.0.14
> ### (2023-09-27)
> 
> * patch: Add custom build docs [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-4.0.13
> ### (2023-09-26)
> 
> * balena-rollback: Add support for balena bootloader [Michal Toman]
> * hostapp-update-hooks: Add hook for balena bootloader [Michal Toman]
> * initrdscripts: add a script that switches between rootA and rootB [Michal Toman]
> * initrdscripts: make kexec script more robust [Michal Toman]
> * initrdscripts: add missing dependencies to rootfs script [Michal Toman]
> * balena-image-bootloader-initramfs: Add balena bootloader [Alex Gonzalez]
> 

</details>

# v4.0.12+rev1
## (2023-09-25)

* Update layers/meta-openembedded to a88cb922f91fda95e8a584cee3092083d5ad3e98 [Self-hosted Renovate Bot]

# v4.0.12
## (2023-09-25)


<details>
<summary> Update layers/meta-balena to 4fe79e7ee65f47c0a5baebbd82b35aec71d92fbd [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.12
> ### (2023-09-25)
> 
> * Check if SUPERVISOR_OVERRIDE_LOCK is set [jaomaloy]
> * Check and get service lockfiles on HUP reboot [jaomaloy]
> 

</details>

# v4.0.11
## (2023-09-21)


<details>
<summary> Update layers/meta-balena to 2afff0f8f102e7525f41c81c6c41d0c184a6e5be [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.11
> ### (2023-09-21)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.40 [Leandro Motta Barros] </summary>
> 
>> ### balena-engine-20.10.40
>> #### (2023-09-11)
>> 
>> * Re-vendor to get the containerd-shim-runc-v2 sources [Leandro Motta Barros]
>> * Default to io.containerd.runc.v2 [Robert Günzler]
>> 
> 
> </details>
> 
> 

</details>

# v4.0.10+rev1
## (2023-09-21)

* Update balena-os/github-workflows to v0.0.22 [Self-hosted Renovate Bot]

# v4.0.10
## (2023-09-20)


<details>
<summary> Update layers/meta-balena to 966f4447225b4d7def470789ca6239067c22591d [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.10
> ### (2023-09-20)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.12.2 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.12.2
>> #### (2023-09-15)
>> 
>> * Dump target-state to hostOS tmp dir [jaomaloy]
>> 
> 
> </details>
> 
> 

</details>

# v4.0.9+rev1
## (2023-09-18)

* Update .gitmodules with submodule branch information [Kyle Harding]

# v4.0.9
## (2023-09-16)


<details>
<summary> Update layers/meta-balena to 8f952b7a5c8db38d6c674c2a0bef577c743ba2f0 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.9
> ### (2023-09-15)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 397a10f [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.29
>> #### (2023-09-14)
>> 
>> * Update balena-os/leviathan-worker to v2.9.23 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.28
>> #### (2023-09-12)
>> 
>> * Update balena-os/leviathan-worker to v2.9.22 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-4.0.8
> ### (2023-09-15)
> 
> * Enable back ModemManager AT commands through D-Bus and	mmcli [Zahari Petkov]
> 

</details>

# v4.0.7
## (2023-09-14)


<details>
<summary> Update layers/meta-balena to 3c2bfbdb10a51ef5b3fd3f7e59888645f2029ecc [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.7
> ### (2023-09-14)
> 
> * Update tibdex/github-app-token action to v2 [Self-hosted Renovate Bot]
> 
> ## meta-balena-4.0.6
> ### (2023-09-13)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.12.1 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.12.1
>> #### (2023-08-21)
>> 
>> * Bump sqlite3 to 5.1.6 [Felipe Lalanne]
>> * Bump knex to v2.5.1 [Felipe Lalanne]
>> 
> 
> </details>
> 
> 
> ## meta-balena-4.0.5
> ### (2023-09-13)
> 
> * tests: os: retry healthcheck disable [rcooke-warwick]
> 

</details>

# v4.0.4
## (2023-09-11)


<details>
<summary> Update layers/meta-balena to 5ebb6671a99eaaa577e03fd16290d25493d05ee2 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.4
> ### (2023-09-11)
> 
> * renovate updates patch only [ab77]
> 

</details>

# v4.0.3
## (2023-09-09)


<details>
<summary> Update layers/meta-balena to 3cdf98b11926bdbf27fb7870326a3f5d05e67e11 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.3
> ### (2023-09-09)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 0acfe61 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.27
>> #### (2023-09-06)
>> 
>> * Update actions/upload-artifact digest to a8a3f3a [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.26
>> #### (2023-09-04)
>> 
>> * Update core/contracts digest to 518a1d4 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v4.0.2
## (2023-09-09)


<details>
<summary> Update layers/meta-balena to 5e772f467a81643ad3b78007ce9662df03782bc1 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.2
> ### (2023-09-08)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.39 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.39
>> #### (Invalid date)
>> 
>> * Don't enable AppArmor if `apparmor_parser` is not present [Leandro Motta Barros]
>> 
> 
> </details>
> 
> 

</details>

# v4.0.1
## (2023-09-08)


<details>
<summary> Update layers/meta-balena to 6db6c7c9774bf58dc4676816280f81fae83df78e [Self-hosted Renovate Bot] </summary>

> ## meta-balena-4.0.1
> ### (2023-09-08)
> 
> * classes: sign: add a retry to the signing call [Alex Gonzalez]
> 
> ## meta-balena-4.0.0
> ### (2023-09-06)
> 
> * Update actions/checkout action to v4 [Self-hosted Renovate Bot]
> 

</details>

# v3.2.12
## (2023-09-06)


<details>
<summary> Update layers/meta-balena to c0508d3c1ae14f7f4c80312b044cc4a1efa46c60 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.12
> ### (2023-09-06)
> 
> * timesync-https: skip time sync if connectivity URI is null [Alex Gonzalez]
> * README: update time in the OS section [Alex Gonzalez]
> 

</details>

# v3.2.11+rev2
## (2023-09-04)


<details>
<summary> Update contracts to 518a1d424f09a11dc1b60a16026bfe8ffe07ca78 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.72
> ### (2023-09-04)
> 
> * raspberrypi4-unipi-neuron: Add new device type [Florin Sarbu]
> 

</details>

# v3.2.11+rev1
## (2023-09-02)


<details>
<summary> Update contracts to ca46c341b263adfd70071288d669f7479983f326 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.71
> ### (2023-08-29)
> 
> * Add the BeagleBone AI-64. [Lisandro Damián Nicanor Pérez Meyer]
> 

</details>

# v3.2.11
## (2023-09-01)


<details>
<summary> Update layers/meta-balena to c1fb1e6bc532507ed9084ba613a481a6a7dbd466 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.11
> ### (2023-09-01)
> 
> * Update tibdex/github-app-token action to v1.8.2 [Self-hosted Renovate Bot]
> 
> ## meta-balena-3.2.10
> ### (2023-09-01)
> 
> * meta-resin-pyro: do not apply further modemmanager updates [Alex Gonzalez]
> 
> ## meta-balena-3.2.9
> ### (2023-09-01)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to b353754 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.25
>> #### (Invalid date)
>> 
>> * Update balena-os/leviathan-worker to v2.9.21 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.24
>> #### (Invalid date)
>> 
>> * Update balena-os/leviathan-worker to v2.9.20 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.23
>> #### (Invalid date)
>> 
>> * Update balena-os/leviathan-worker to v2.9.19 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.22
>> #### (Invalid date)
>> 
>> * add nocache flash to balena push [rcooke-warwick]
>> 
>> ### leviathan-2.28.21
>> #### (Invalid date)
>> 
>> * patch: Update client dependencies [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.28.20
>> #### (Invalid date)
>> 
>> * patch: Clarify env variables in Documentation [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.28.19
>> #### (Invalid date)
>> 
>> * patch: Add .nojekyll file to docs [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.28.18
>> #### (2023-08-29)
>> 
>> * patch: Resolve dead links in README [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.28.17
>> #### (2023-08-29)
>> 
>> * Update core/contracts digest to ca46c34 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.16
>> #### (2023-08-25)
>> 
>> * Update core/contracts digest to d61d911 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.15
>> #### (2023-08-25)
>> 
>> * Update actions/checkout digest to f43a0e5 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.14
>> #### (2023-08-25)
>> 
>> * Remove custom automerge rules and use the inherited rules [Kyle Harding]
>> 
>> ### leviathan-2.28.13
>> #### (2023-08-25)
>> 
>> * patch: Exit GH job if tests fails [Vipul Gupta (@vipulgupta2048)]
>> 
> 
> </details>
> 
> 

</details>

# v3.2.8
## (2023-08-24)


<details>
<summary> Update layers/meta-balena to 9b15abeeb36a1e2a8e1b382a1f9b00b3c034371c [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.8
> ### (2023-08-24)
> 
> * meta-balena-warrior: modemmanager: use v 1.18.4 [Alex Gonzalez]
> * meta-balena-warrior: libmqmi: use v 1.30.2 [Alex Gonzalez]
> * meta-balena-warrior: libmbim: use v 1.26.2 [Alex Gonzalez]
> 

</details>

# v3.2.7
## (2023-08-24)


<details>
<summary> Update layers/meta-balena to d0fb824dca1869d27592e5c48b757cbf95ae106f [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.7
> ### (2023-08-24)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to e7622aa [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.12
>> #### (2023-08-23)
>> 
>> * Update balena-os/leviathan-worker to v2.9.18 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v3.2.6+rev1
## (2023-08-24)


<details>
<summary> Update contracts to d61d9118688241409d15a3ba10e963f9a202e347 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.70
> ### (2023-08-23)
> 
> * Add alpine 3.18 [Kyle Harding]
> 

</details>

# v3.2.6
## (2023-08-24)


<details>
<summary> Update layers/meta-balena to e390695280de65b7e451afe624daaeea31dde595 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.6
> ### (2023-08-23)
> 
> * resin-u-boot.class: Fix for older u-boot versions [Alex Gonzalez]
> 

</details>

# v3.2.5+rev1
## (2023-08-22)


<details>
<summary> Update contracts to 10b9852d5826601854c35be13555647ca65bdb54 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.69
> ### (2023-08-22)
> 
> * Remove Ubuntu Impish and Kinetic and add Lunar [Kyle Harding]
> 

</details>

# v3.2.5
## (2023-08-22)


<details>
<summary> Update layers/meta-balena to b65f4a096bfae592e7f02acf7dd0be2110c84ae9 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.5
> ### (2023-08-22)
> 
> * contributing-device-support.md: Clarify repo set-up in balenaOS org for private device types [Florin Sarbu]
> 

</details>

# v3.2.4+rev1
## (2023-08-22)


<details>
<summary> Update contracts to d09ff464591acafff8da686110ecc315f94745fa [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.68
> ### (2023-08-15)
> 
> * iot-gate-imx8plus: Improve provisioning instructions for Windows [Alexandru Costache]
> 

</details>

# v3.2.4
## (2023-08-21)


<details>
<summary> Update layers/meta-balena to ab712a25ab4b9747037fc2a20f76e1d0b6f49e5e [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.4
> ### (2023-08-21)
> 
> * tests: cloud: lockfile: change test order [rcooke-warwick]
> 

</details>

# v3.2.3
## (2023-08-21)


<details>
<summary> Update layers/meta-balena to ab4a4bdbce4c33a63a24f9d969f18711ddbfdc96 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.3
> ### (2023-08-21)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 26e6cea [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.11
>> #### (2023-08-18)
>> 
>> * improve autokit quickstart [rcooke-warwick]
>> 
>> ### leviathan-2.28.10
>> #### (2023-08-18)
>> 
>> * patch: Update suites dependencies to latest [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.28.9
>> #### (2023-08-18)
>> 
>> * patch: Add balenaCloud configurable environments to e2e [Vipul Gupta (@vipulgupta2048)]
>> 
> 
> </details>
> 
> 

</details>

# v3.2.2
## (2023-08-18)


<details>
<summary> Update layers/meta-balena to ba317bb80bb108576d8421a81547bf9cfdad1faf [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.2
> ### (2023-08-18)
> 
> * modemmanager: hold ModemManager 1.14.2 on Thud [Alex Gonzalez]
> * meta-balena-thud: libqmi: Use v1.26.0 [Alex Gonzalez]
> * meta-balena-thud: libmbim: use v 1.24.2 [Alex Gonzalez]
> 

</details>

# v3.2.1
## (2023-08-17)


<details>
<summary> Update layers/meta-balena to ec885550473b00b86e986f84bfd74f06a137fd24 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.1
> ### (2023-08-17)
> 
> * meta-balena-thud: adapt migrate module dependencies [Alex Gonzalez]
> 

</details>

# v3.2.0
## (2023-08-17)


<details>
<summary> Update layers/meta-balena to 87546c158a40798749c94fdab9355e3c39920490 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.2.0
> ### (2023-08-17)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.12.0 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.12.0
>> #### (2023-08-17)
>> 
>> * Update README [Felipe Lalanne]
>> * Replace node-dbus with @balena/systemd [Felipe Lalanne]
>> * Replace dbus test service with mock-systemd-bus [Felipe Lalanne]
>> * Update to nodejs 18 [Pagan Gazzard]
>> 
> 
> </details>
> 
> 

</details>

# v3.1.13
## (2023-08-16)


<details>
<summary> Update layers/meta-balena to eeb57a87d32b9dafb4656a5a598a57da425892e4 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.13
> ### (2023-08-16)
> 
> * Integration layers: mobile-broadband-provider: fix fetch failure [Alex Gonzalez]
> 

</details>

# v3.1.12
## (2023-08-15)


<details>
<summary> Update layers/meta-balena to 07e9c06daa0b46154a241b448569c89ab307b6e7 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.12
> ### (2023-08-15)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.14 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.14
>> #### (2023-08-14)
>> 
>> * Update balena-io/deploy-to-balena-action to v0.28.0 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-3.1.11
> ### (2023-08-12)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.13 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.13
>> #### (2023-08-10)
>> 
>> * patch: Remove reference of override_lock variable [Vipul Gupta]
>> 
> 
> </details>
> 
> 

</details>

# v3.1.10
## (2023-08-12)


<details>
<summary> Update layers/meta-balena to e6802f52d479d4ac76622dc6049740c03b0172c2 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.10
> ### (2023-08-12)
> 
> * hostapp-update: bind-mount /sys for Jetson efivars [Alexandru Costache]
> 

</details>

# v3.1.9+rev1
## (2023-08-11)

* Update build instructions in README [Alex Gonzalez]

# v3.1.9
## (2023-08-11)


<details>
<summary> Update layers/meta-balena to b7d25711fe3895125b92a0ff2852aa82f5c75cee [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.9
> ### (2023-08-10)
> 
> * tests: secureboot: add test for module signing [Joseph Kogut]
> 
> ## meta-balena-3.1.8
> ### (2023-08-09)
> 
> * tests: hup: retry sending image if fails [rcooke-warwick]
> 

</details>

# v3.1.7
## (2023-08-08)


<details>
<summary> Update layers/meta-balena to a54f1b2a8253d564634789283980d54004201bdf [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.7
> ### (2023-08-08)
> 
> * tests: os: eng. healthcheck: retry timeout change [rcooke-warwick]
> 

</details>

# v3.1.6+rev2
## (2023-08-04)


<details>
<summary> Update contracts to bd81b500fe74976567485afa39f6bbab3e60dd77 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.67
> ### (2023-08-03)
> 
> * Fix conditional when installing libssl1.1 [Kyle Harding]
> 
> ## contracts-2.0.66
> ### (2023-08-03)
> 
> * Fix a condition where /etc/nsswitch.conf exists and the build fails [Kyle Harding]
> 

</details>

# v3.1.6+rev1
## (2023-08-03)


<details>
<summary> Update contracts to bf0ec3d5a42dae4babeed8485030a0ca50f6fde3 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.65
> ### (2023-08-02)
> 
> * Replace ifupdown with ifupdown-ng for alpine edge [Kyle Harding]
> 
> ## contracts-2.0.64
> ### (2023-08-02)
> 
> * Remove OpenJDK v7 as it has been removed from alpine edge [Kyle Harding]
> 

</details>

# v3.1.6
## (2023-08-02)


<details>
<summary> Update layers/meta-balena to a84dc6fbc5967f67acf0d12f4fe5a9081a70cb63 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.6
> ### (2023-08-02)
> 
> * resin-init-flasher: Allow background device registration [Michal Toman]
> 
> ## meta-balena-3.1.5
> ### (2023-08-01)
> 
> * Reduce scope of app token used for backports and ESR [Kyle Harding]
> 
> ## meta-balena-3.1.4
> ### (Invalid date)
> 
> * kernel-balena: remove mispelled config setting [Alex Gonzalez]
> 

</details>

# v3.1.3+rev1
## (2023-08-01)

* Update balena-os/github-workflows to v0.0.21 [Self-hosted Renovate Bot]

# v3.1.3
## (2023-07-28)


<details>
<summary> Update layers/meta-balena to 3df341dcfa5681fc27d0713814635ddfe20d6a17 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.3
> ### (2023-07-28)
> 
> * resin-init-flasher: Install the dispatcher scripts to installation media [Alex Gonzalez]
> * balena-net-config: populate the dispatcher bind mount [Alex Gonzalez]
> * resin-mounts: add dispatcher.d bind mount [Alex Gonzalez]
> 

</details>

# v3.1.2
## (2023-07-27)


<details>
<summary> Update layers/meta-balena to 5dbd59262ff28b0036e2730d428499e134343c36 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.2
> ### (2023-07-27)
> 
> * grub-conf: Do not hardcode the path for grub_extraenv [Michal Toman]
> 

</details>

# v3.1.1
## (2023-07-26)


<details>
<summary> Update layers/meta-balena to ced059b1f06281129434311dddc8ddab3d65fb5b [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.1
> ### (2023-07-26)
> 
> * linux/kernel-devsrc: Fix aarch64 kernel-headers-test build [Alexandru Costache]
> 

</details>

# v3.1.0
## (2023-07-26)


<details>
<summary> Update layers/meta-balena to 76a64e46ebf953fba9e78aa7e60892113ccb9ad7 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.1.0
> ### (2023-07-25)
> 
> * linux-firmware: upgrade 20210511 -> 20230404 [Joseph Kogut]
> * common: firmware: repackage iwlwifi-quz-a0-hr-b0 [Joseph Kogut]
> * common: firmware: repackage iwlwifi-cc-a0 [Joseph Kogut]
> * compat: connectivity: drop deprecated iwlwifi files [Joseph Kogut]
> * compat: install linux-firmware-iwlwifi-3160 [Joseph Kogut]
> 

</details>

# v3.0.17
## (2023-07-25)


<details>
<summary> Update layers/meta-balena to 424c259104716586e450738c7de6fb7ef3472a02 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.17
> ### (2023-07-25)
> 
> * balena-image: Install extra_uEnv for all boards that use u-boot [Alexandru Costache]
> 
> ## meta-balena-3.0.16
> ### (2023-07-22)
> 
> * modemmanager: increase qmi port open timeout [Alexandru Costache]
> * Update ModemManager to v1.20.6 [Zahari Petkov]
> 

</details>

# v3.0.15
## (2023-07-20)


<details>
<summary> Update layers/meta-balena to a20f839eb56d1636e9905c4809e27c4c318977e8 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.15
> ### (2023-07-20)
> 
> * tests: cloud: sv-timer: account for conn. error [rcooke-warwick]
> * tests: cloud: use local ssh for sv timer test [rcooke-warwick]
> * tests: cloud: remove preload log check [rcooke-warwick]
> * tests: allow for configurable BC env [rcooke-warwick]
> 

</details>

# v3.0.14
## (2023-07-20)


<details>
<summary> Update layers/meta-balena to e378e5c5ac8186c1d8164a05f8aa669c1fe97ed9 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.14
> ### (2023-07-20)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.12 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.12
>> #### (2023-07-19)
>> 
>> * mount-partitions: do not hardcode partition types [Alex Gonzalez]
>> 
>> ### balena-supervisor-14.11.11
>> #### (2023-07-12)
>> 
>> * backends: Add Jetson Orin NANO custom device-tree support [Alexandru Costache]
>> 
> 
> </details>
> 
> 
> ## meta-balena-3.0.13
> ### (2023-07-19)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4e4c1bb [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.8
>> #### (2023-07-19)
>> 
>> * Update balena-os/leviathan-worker to v2.9.13 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.7
>> #### (2023-07-18)
>> 
>> * update e2e tests to use sshconfig [rcooke-warwick]
>> * core: allow configurable ssh target [rcooke-warwick]
>> 
> 
> </details>
> 
> 

</details>

# v3.0.12+rev3
## (2023-07-19)

* conf/layer: Mask meta-balena ModemManager recipes [Alexandru Costache]

# v3.0.12+rev2
## (2023-07-17)

* Update balena-os/github-workflows to [Self-hosted Renovate Bot]

# v3.0.12+rev1
## (2023-07-17)

* recipes-bsp/u-boot: Rework patches for Kirkstone [Alexandru Costache]

# v3.0.12
## (2023-07-17)


<details>
<summary> Update layers/meta-balena to 31843b108269c3147c8ae14b75ec533ea1b52ca5 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.12
> ### (2023-07-16)
> 
> * tests/os: skip boot switch during provisioning [Alexandru Costache]
> 
> ## meta-balena-3.0.11
> ### (2023-07-14)
> 
> * .github/workflows: Replace GitHub PAT with ephemeral app tokens [Kyle Harding]
> 
> ## meta-balena-3.0.10
> ### (2023-07-14)
> 
> * initrdscripts: make initramfs-module-cryptsetup pull libgcc in [Michal Toman]
> 
> ## meta-balena-3.0.9
> ### (2023-07-13)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to b1581a2 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.6
>> #### (2023-07-13)
>> 
>> * Update balena-os/leviathan-worker to v2.9.12 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.5
>> #### (2023-07-13)
>> 
>> * Update balena-os/leviathan-worker to v2.9.11 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v3.0.8+rev3
## (2023-07-16)

* u-boot: check if kernel and dtb have been loaded before crc checks [Alexandru Costache]

# v3.0.8+rev2
## (2023-07-13)

* recipes-connectivity: Port ModemManager update [Alexandru Costache]

# v3.0.8+rev1
## (2023-07-12)


<details>
<summary> Update balena-yocto-scripts to 45e32821ac6e3efba81e24a21e417a375da5e154 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.34
> ### (2023-07-12)
> 
> * Remove all traces of --skip-discontinued [Florin Sarbu]
> * barys: Remove documenting the --skip-discontinued option [Florin Sarbu]
> 
> ## balena-yocto-scripts-1.19.33
> ### (2023-07-10)
> 
> * Update device-types package from v10.3.0 to v10.5.1 [Alex Gonzalez]
> * barys: remove option to skip discontinued device types [Alex Gonzalez]
> * balena-lib: remove balena_lib_get_dt_state [Alex Gonzalez]
> * jenkins_build: remove discontinued device check [Alex Gonzalez]
> * balena-deploy: remove discontinued check [Alex Gonzalez]
> 

</details>

# v3.0.8
## (2023-07-10)


<details>
<summary> Update layers/meta-balena to d36ec27a6f467d936e93a0f4c64f59cd917a00a2 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.8
> ### (2023-07-10)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to e081190 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.4
>> #### (2023-07-07)
>> 
>> * Update balena-os/leviathan-worker to v2.9.10 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v3.0.7
## (2023-07-10)


<details>
<summary> Update layers/meta-balena to 00f65638c2398d9e67b0053b52cc39446fec496f [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.7
> ### (2023-07-06)
> 
> * bail out in kexec initramfs hook on failure [Joseph Kogut]
> 

</details>

# v3.0.6+rev1
## (2023-07-10)

* u-boot: Run CRC32 checks [Alexandru Costache]

# v3.0.6
## (2023-07-06)


<details>
<summary> Update layers/meta-balena to f7963b6b6d2cafd4d2b9ab4cfb12052d1afa0e53 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.6
> ### (2023-07-06)
> 
> * kernel-devsrc: fix for v6.1+ [Alex Gonzalez]
> 

</details>

# v3.0.5
## (2023-07-06)


<details>
<summary> Update layers/meta-balena to 5fca7f6bd85c00824689bedb2ceb4ee3fb5faad2 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.5
> ### (2023-07-06)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.10 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.10
>> #### (2023-07-05)
>> 
>> * Add revpi-connect-s to Raspberry Pi variants [Florin Sarbu]
>> 
> 
> </details>
> 
> 
> ## meta-balena-3.0.4
> ### (2023-07-05)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.38 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.38
>> #### (2023-07-03)
>> 
>> * Document a couple of troubleshooting tips [Leandro Motta Barros]
>> 
> 
> </details>
> 
> 

</details>

# v3.0.3
## (2023-07-05)


<details>
<summary> Update layers/meta-balena to 744eb2021a797c2e2b116e791c395cd0e6b133d7 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.3
> ### (2023-07-05)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.9 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.9
>> #### (2023-06-28)
>> 
>> * Remove the 'Stopped' status for services [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v3.0.2
## (2023-07-05)


<details>
<summary> Update layers/meta-balena to fac2a045b028c533f12b67712d663cfd3a360649 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.2
> ### (2023-07-05)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 498d4cb [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.28.3
>> #### (2023-07-05)
>> 
>> * Update balena-os/leviathan-worker to v2.9.9 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.2
>> #### (2023-07-05)
>> 
>> * Update core/contracts digest to 6e3d563 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.28.1
>> #### (2023-07-05)
>> 
>> * patch: Pass env variables to client [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.28.0
>> #### (Invalid date)
>> 
>> * minor: Make client work with different balenaCloud environments [Vipul Gupta (@vipulgupta2048)]
>> 
> 
> </details>
> 
> 

</details>

# v3.0.1
## (2023-07-04)


<details>
<summary> Update layers/meta-balena to 0232d66721fc127cc14e5078bbc811d50b3cf7a4 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.1
> ### (2023-07-04)
> 
> * docs: Explain TPM ownership and possible TPM fill-up with secure boot [Michal Toman]
> * docs: Recommend BIOS password and no F-key shortcuts with secure boot [Michal Toman]
> 

</details>

# v3.0.0
## (2023-07-04)


<details>
<summary> Update layers/meta-balena to 05dfed30f590eb14e1721a471262d64e798dea46 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-3.0.0
> ### (2023-07-04)
> 
> * mkfs-hostapp-native: Allow the compile task to access the network [Alex Gonzalez]
> * mkfs-hostapp-native: Use image tags instead of parsing docker output [Alex Gonzalez]
> * kernel-headers-test: Use image tags instead of parsing docker output [Alex Gonzalez]
> * kernel-headers-test: Allow network access for compile task [Alex Gonzalez]
> * kernel-modules-headers: use kernel-devsrc to provide kernel headers [Alex Gonzalez]
> 

</details>

# v2.115.18+rev1
## (2023-06-29)


<details>
<summary> Update contracts to 6e3d563f610303a24d0cbf43839919e451879899 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.63
> ### (2023-06-29)
> 
> * sw.os+hw.device-type: Add ubuntu and debian distro configs for Orin Nano [Alexandru Costache]
> 

</details>

# v2.115.18
## (2023-06-29)


<details>
<summary> Update layers/meta-balena to c087c2dbcff4ed666bbad7901fe0f28794c99bc0 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.18
> ### (2023-06-29)
> 
> * resin-init-flasher: Increase size of LUKS header to 16MB [Michal Toman]
> 

</details>

# v2.115.17
## (2023-06-28)


<details>
<summary> Update layers/meta-balena to 2df4a2410980aa482ebc6355e329a055917fa09d [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.17
> ### (2023-06-28)
> 
> * balena-keys: add SIGN_KMOD_KEY_APPEND [Joseph Kogut]
> 

</details>

# v2.115.16
## (2023-06-28)


<details>
<summary> Update layers/meta-balena to c2004fe8aea1c95bccb4151079cbfb63c07e864c [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.16
> ### (2023-06-28)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.8 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.8
>> #### (2023-06-23)
>> 
>> * Parse container exit error message instead of status [Christina W]
>> 
> 
> </details>
> 
> 

</details>

# v2.115.15
## (2023-06-28)


<details>
<summary> Update layers/meta-balena to c2e6ca9d57fd7214fe7c078591741a9c0fa6de73 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.15
> ### (2023-06-28)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.37 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.37
>> #### (2023-06-26)
>> 
>> * Bugfix: concatReadSeekCloser.Read() with buffers of any size [Leandro Motta Barros]
>> * Minor code and comments tweaks [Leandro Motta Barros]
>> 
> 
> </details>
> 
> 

</details>

# v2.115.14
## (2023-06-27)


<details>
<summary> Update layers/meta-balena to 515a2063746f0a5a1aea47cd6064673f7e80a716 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.14
> ### (2023-06-27)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to a19d6ef [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.27.9
>> #### (2023-06-27)
>> 
>> * Update balena-os/leviathan-worker to v2.9.8 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.27.8
>> #### (2023-06-27)
>> 
>> * Update core/contracts digest to 6c4386a [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.27.7
>> #### (2023-06-22)
>> 
>> * patch: Update QEMU getting started guide [Vipul Gupta (@vipulgupta2048)]
>> 
> 
> </details>
> 
> 

</details>

# v2.115.13+rev1
## (2023-06-27)


<details>
<summary> Update contracts to 6c4386a7b918796f26b7e06e8ee5585403330e4f [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.62
> ### (2023-06-27)
> 
> * hw.device-type: Add Jetson Orin Nano Devkit 8GB (SD) module [Alexandru Costache]
> 

</details>

# v2.115.13
## (2023-06-26)


<details>
<summary> Update layers/meta-balena to 87c91cdae3ca87e44a9417627c260701a5f85df9 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.13
> ### (2023-06-26)
> 
> * os-helpers: Fix os-helpers-api build warnings [Alex Gonzalez]
> 

</details>

# v2.115.12
## (2023-06-23)


<details>
<summary> Update layers/meta-balena to f50614c3a4c7e6db317d4404368827508d8fce82 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.12
> ### (2023-06-23)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.7 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.7
>> #### (2023-06-19)
>> 
>> * Fix /v2/applications/state endpoint [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.11.6
>> #### (2023-06-19)
>> 
>> * Add fail-safe to test the image architecture [Felipe Lalanne]
>> * Use multi-arch in dockerfile [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.11.5
>> #### (2023-06-19)
>> 
>> * Improve tests surrounding Engine-host race patch [Christina Ying Wang]
>> 
>> ### balena-supervisor-14.11.4
>> #### (2023-06-19)
>> 
>> * Specify fs type when mounting partitions to prevent "Can't open blockdev" warnings [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v2.115.11
## (2023-06-21)


<details>
<summary> Update layers/meta-balena to 2d298dfd21cc69271a25642a74608ff39c9ca33f [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.11
> ### (2023-06-21)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 09eff9c [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.27.6
>> #### (2023-06-19)
>> 
>> * Update balena-os/leviathan-worker to v2.9.7 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.27.5
>> #### (2023-06-19)
>> 
>> * tests: only do serial file read with testbot [rcooke-warwick]
>> * core: enable serial executeCommandinHostOS [rcooke-warwick]
>> 
>> ### leviathan-2.27.4
>> #### (2023-06-16)
>> 
>> * Update alpine Docker tag to v3.18.2 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.27.3
>> #### (2023-06-16)
>> 
>> * Update core/contracts digest to c777910 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.27.2
>> #### (2023-06-16)
>> 
>> * patch: Revert "minor: Add Leviathan Test Helpers" [Vipul Gupta]
>> 
>> ### leviathan-2.27.1
>> #### (2023-06-09)
>> 
>> * Update Pin dependencies [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v2.115.10
## (2023-06-21)


<details>
<summary> Update layers/meta-balena to f420c91e38843f5cf9b3f68122ee8cb71f9f605f [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.10
> ### (2023-06-21)
> 
> * resin-init-flasher: Format encrypted partitions as LUKS2 [Michal Toman]
> 
> ## meta-balena-2.115.9
> ### (2023-06-15)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.3 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.3
>> #### (2023-06-15)
>> 
>> * Update balena-io/deploy-to-balena-action to v0.27.0 [Self-hosted Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v2.115.8+rev2
## (2023-06-19)


<details>
<summary> Update balena-yocto-scripts to 91474e62b74d6390c285d1033b34f77092fe1824 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.32
> ### (2023-06-19)
> 
> * balena-deploy: Newer meta-balena do not create a kernel_source tarball [Alex Gonzalez]
> 

</details>

# v2.115.8+rev1
## (2023-06-14)


<details>
<summary> Update contracts to c777910763b2476da6648200ab00629755b24da2 [Self-hosted Renovate Bot] </summary>

> ## contracts-2.0.61
> ### (2023-06-14)
> 
> * hw/device-type: Update contract.json for iot-gate-imx8 [Alexandru Costache]
> 

</details>

# v2.115.8
## (2023-06-14)


<details>
<summary> Update layers/meta-balena to 9760ab707b5c48d9a67ccacee61eacb063e14ac0 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.8
> ### (2023-06-14)
> 
> * balena_check_crc: Add helper u-boot command for crc manipulation [Alexandru Costache]
> 

</details>

# v2.115.7
## (2023-06-09)


<details>
<summary> Update layers/meta-balena to d6546982c2e7777336a00b4d7e289cadc3efb714 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.7
> ### (2023-06-09)
> 
> * README: Add bootloader section [Alexandru Costache]
> 

</details>

# v2.115.6
## (2023-06-08)


<details>
<summary> Update layers/meta-balena to 92a2e312bc49b6c35402efc528b035a66d9969ef [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.6
> ### (2023-06-08)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 62e4099 [Self-hosted Renovate Bot] </summary>
> 
>> ### leviathan-2.27.0
>> #### (2023-05-29)
>> 
>> * Update alpine Docker tag to v3.18.0 [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.26.1
>> #### (2023-05-29)
>> 
>> * Update core/contracts digest to fd4af4e [Self-hosted Renovate Bot]
>> 
>> ### leviathan-2.26.0
>> #### (2023-05-29)
>> 
>> * Update balena-cli to v16.1.0 with arm64 binaries [Kyle Harding]
>> 
> 
> </details>
> 
> 

</details>

# v2.115.5+rev1
## (2023-06-08)


<details>
<summary> Update balena-yocto-scripts to e9f9ef5b729ac01f0b8efe0a16187fbb00d0bf54 [Self-hosted Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.31
> ### (2023-06-05)
> 
> * balena-deploy: add a compressed licenses tarball to the deploy artifacts [Alex Gonzalez]
> 

</details>

# v2.115.5
## (2023-06-08)


<details>
<summary> Update layers/meta-balena to 7c31e98312e50f7cc6380b00701c6ed8ff3da216 [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.5
> ### (2023-06-08)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.2 [Self-hosted Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.2
>> #### (2023-06-05)
>> 
>> * Handle Engine-host race condition for "always" and "unless-stopped" restart policy [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

* Remove pull_request_target event run for ESR targets [Alex Gonzalez]

# v2.115.4+rev1
## (2023-06-05)

* u-boot: Fix various boot issues [Alexandru Costache]

# v2.115.4
## (2023-06-01)


<details>
<summary> Update layers/meta-balena to f06ec1fc32f6c5baa0c734eaf9e94ee88f7993bb [Self-hosted Renovate Bot] </summary>

> ## meta-balena-2.115.4
> ### (2023-06-01)
> 
> * docs: Make secure boot docs more detailed [Michal Toman]
> 

</details>

# v2.115.3+rev1
## (2023-05-31)

* Update balena-os/github-workflows to [Self-hosted Renovate Bot]

# v2.115.3
## (2023-05-29)


<details>
<summary> Update layers/meta-balena to 60cfd8a3761501274de5f189fd8d52dd75cfbe42 [Renovate Bot] </summary>

> ## meta-balena-2.115.3
> ### (2023-05-29)
> 
> * resin-init-flasher: check that commands exist before calling [Alex Gonzalez]
> 
> ## meta-balena-2.115.2
> ### (2023-05-28)
> 
> * os-helpers: do not fail build if API tests fail [Alex Gonzalez]
> 

</details>

# v2.115.1+rev2
## (2023-05-23)


<details>
<summary> Update balena-yocto-scripts to f2a164e0acaaa66795d5f31af248f1743dd0ffb7 [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.30
> ### (2023-05-23)
> 
> * generate_ami: opt-in secure boot when using signed images [Alex Gonzalez]
> * balena-generate-ami: comply with default AMI quotas [Alex Gonzalez]
> 

</details>

# v2.115.1+rev1
## (2023-05-19)


<details>
<summary> Update balena-yocto-scripts to 063493eb51bbaecce4fde37f6fe042bfdc647b71 [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.29
> ### (2023-05-19)
> 
> * balena-deploy: add secureBoot feature into contract [Alex Gonzalez]
> 

</details>

# v2.115.1
## (2023-05-17)


<details>
<summary> Update layers/meta-balena to 5bf3a7b37f4e33264629144c9bf355b4d81c1dee [Renovate Bot] </summary>

> ## meta-balena-2.115.1
> ### (2023-05-17)
> 
> * tests: config: set both network options to false [rcooke-warwick]
> * tests: hup: use contract to configure network [rcooke-warwick]
> * tests: cloud: use contract to configure network [rcooke-warwick]
> * tests: os: use contract to configure network [rcooke-warwick]
> 

</details>

# v2.115.0
## (2023-05-12)


<details>
<summary> Update layers/meta-balena to e86e103292e67dda18ca243e46721e65cd89c577 [Renovate Bot] </summary>

> ## meta-balena-2.115.0
> ### (2023-05-12)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.11.1 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.11.1
>> #### (2023-05-11)
>> 
>> * Fix `sw.arch` typo when testing contracts [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.11.0
>> #### (2023-05-10)
>> 
>> * Add `arch.sw` to the valid container requirements [Felipe Lalanne]
>> * Allow using slug to validate hw.device-type contract [Felipe Lalanne]
>> * Simplify and move lib/contract.spec.ts to tests/unit [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.10.11
>> #### (2023-05-08)
>> 
>> * Add information about hdmi port 2 config vars [Felipe Lalanne]
>> * Update table formatting on configurations.md [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.25
## (2023-05-12)


<details>
<summary> Update layers/meta-balena to 39982e107a500e0ebdacfd0d5ae33576cf2e24b4 [Renovate Bot] </summary>

> ## meta-balena-2.114.25
> ### (2023-05-12)
> 
> * tests: hup: enable boot-switch skip [rcooke-warwick]
> * tests: cloud: enable boot-switch skip Commit body [rcooke-warwick]
> * tests: os: enable boot-switch skip [rcooke-warwick]
> 

</details>

# v2.114.24
## (2023-05-11)


<details>
<summary> Update layers/meta-balena to d0b1a5a80c691e752dd5b396ce7da995507dd619 [Renovate Bot] </summary>

> ## meta-balena-2.114.24
> ### (2023-05-11)
> 
> * resin-init-flasher: add more comments around efi/boot partition split [Michal Toman]
> * resin-init-flasher: reboot into signed flasher when provisioning secure boot [Michal Toman]
> * resin-init-flasher: Fill db EFI variable from esl file instead of auth [Michal Toman]
> 

</details>

# v2.114.23
## (2023-05-06)


<details>
<summary> Update layers/meta-balena to 3f2f215e39c39fc3ef227db665c99fb8ad77ee08 [Renovate Bot] </summary>

> ## meta-balena-2.114.23
> ### (2023-05-06)
> 
> * tests: suites: remove default migration force configuration [Alex Gonzalez]
> * resin-init-flasher: avoid partition labels clashes [Alex Gonzalez]
> * initrdscripts: recovery: set adb default timeouts in minutes [Alex Gonzalez]
> * tests: move installerForceMigration suite configuration to balenaOS section [Alex Gonzalez]
> * tests: simplify accessing config.json data [Alex Gonzalez]
> 

</details>

# v2.114.22
## (2023-05-06)


<details>
<summary> Update layers/meta-balena to ddaac0ccf50d22ac8d0ed6c73022edd40c68b58e [Renovate Bot] </summary>

> ## meta-balena-2.114.22
> ### (2023-05-05)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.36 [Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.36
>> #### (2023-05-04)
>> 
>> * Further improve resilience of image pulls [Leandro Motta Barros]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.21+rev1
## (2023-05-06)


<details>
<summary> Update balena-yocto-scripts to 57226ffa5abafc3001cb275ad6520895c938842a [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.28
> ### (2023-05-06)
> 
> * jenkins_build: accept bitbake extra arguments [Alex Gonzalez]
> 

</details>

# v2.114.21
## (2023-05-05)


<details>
<summary> Update layers/meta-balena to 0f0fec2a68746d8616cc55a06cf636363786bdca [Renovate Bot] </summary>

> ## meta-balena-2.114.21
> ### (2023-05-05)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 256b844 [Renovate Bot] </summary>
> 
>> ### leviathan-2.25.6
>> #### (2023-05-04)
>> 
>> * suite: move installer configuration to balenaOS configuration section [Alex Gonzalez]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.20
## (2023-05-05)


<details>
<summary> Update layers/meta-balena to e2ce4a7a054624967941f4b96500b5bb79c36d1e [Renovate Bot] </summary>

> ## meta-balena-2.114.20
> ### (2023-05-04)
> 
> * Updated the CDS link [Ryan]
> 

</details>

# v2.114.19+rev1
## (2023-05-04)


<details>
<summary> Update contracts to fd4af4e5694608cc0c87d9bff2a5b27b2c5f2f39 [Renovate Bot] </summary>

> ## contracts-2.0.60
> ### (2023-05-04)
> 
> * Fix LED support for ISG-503 [Alexandru Costache]
> 

</details>

# v2.114.19
## (2023-05-04)


<details>
<summary> Update layers/meta-balena to 35a34d76f441fe37ea3d2cbd911558973fdec30c [Renovate Bot] </summary>

> ## meta-balena-2.114.19
> ### (2023-05-04)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to e6180e9 [Renovate Bot] </summary>
> 
>> ### leviathan-2.25.5
>> #### (2023-05-03)
>> 
>> * Update core/contracts digest to 75cd5e9 [Renovate Bot]
>> 
>> ### leviathan-2.25.4
>> #### (2023-05-01)
>> 
>> * Update balena-os/leviathan-worker to v2.9.6 [Renovate Bot]
>> 
>> ### leviathan-2.25.3
>> #### (2023-05-01)
>> 
>> * Update core/contracts digest to 6c6ed28 [Renovate Bot]
>> 
>> ### leviathan-2.25.2
>> #### (2023-04-26)
>> 
>> * suite: add installerForceMigration configuration [Alex Gonzalez]
>> 
>> ### leviathan-2.25.1
>> #### (2023-04-25)
>> 
>> * Update balena-os/leviathan-worker to v2.9.4 [Renovate Bot]
>> 
>> ### leviathan-2.25.0
>> #### (2023-04-20)
>> 
>> * Update Node.js to v18.16.0 [Renovate Bot]
>> 
>> ### leviathan-2.24.5
>> #### (2023-04-20)
>> 
>> * Update alpine Docker tag to v3.17.3 [Renovate Bot]
>> 
>> ### leviathan-2.24.4
>> #### (2023-04-20)
>> 
>> * Update core/contracts digest to 777cd35 [Renovate Bot]
>> 
>> ### leviathan-2.24.3
>> #### (2023-04-17)
>> 
>> * Update balena-os/leviathan-worker to v2.9.2 [Renovate Bot]
>> 
>> ### leviathan-2.24.2
>> #### (2023-04-15)
>> 
>> * docker-compose-qemu: allow to configure internal disk [Alex Gonzalez]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.18
## (2023-05-03)


<details>
<summary> Update layers/meta-balena to 0d43fec5037b2b4be928647e9b626c62c794c6f0 [Renovate Bot] </summary>

> ## meta-balena-2.114.18
> ### (2023-05-03)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.10.10 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.10.10
>> #### (2023-05-03)
>> 
>> * mount-partitions.sh: Add support for encrypted partitions [Michal Toman]
>> 
>> ### balena-supervisor-14.10.9
>> #### (2023-05-03)
>> 
>> * Run test supervisor under a different service name [Kyle Harding]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.17
## (2023-05-03)


<details>
<summary> Update layers/meta-balena to fa0106adb36432f5538f908304e9967c827dcfd4 [Renovate Bot] </summary>

> ## meta-balena-2.114.17
> ### (2023-05-03)
> 
> * test: append installer configuration instead of replacing it [Alex Gonzalez]
> * test: os: use boolean for installer migration flag [Alex Gonzalez]
> 

</details>

# v2.114.16+rev1
## (2023-05-03)


<details>
<summary> Update contracts to 75cd5e9f19d49b8723b7e39033763ca698e1254f [Renovate Bot] </summary>

> ## contracts-2.0.59
> ### (2023-05-03)
> 
> * hw.device-type: Add revpi-connect-s [Obaid Ch]
> 

</details>

# v2.114.16
## (2023-05-03)


<details>
<summary> Update layers/meta-balena to 43bf9f98db7de74bce36141f5e55c4dcffb7e060 [Renovate Bot] </summary>

> ## meta-balena-2.114.16
> ### (2023-05-02)
> 
> * initrdscripts: give the root device a chance to come up before cryptsetup [Michal Toman]
> 

</details>

# v2.114.15
## (2023-04-28)


<details>
<summary> Update layers/meta-balena to 6dea3e6c37f789704d95485ed1ddab2b63226111 [Renovate Bot] </summary>

> ## meta-balena-2.114.15
> ### (2023-04-28)
> 
> * patch: Add additional logs when logging in using balenaSDK [Vipul Gupta (@vipulgupta2048)]
> 

</details>

# v2.114.14
## (2023-04-27)


<details>
<summary> Update layers/meta-balena to e610a1f7d15aaf3795b335e0773680561bee054b [Renovate Bot] </summary>

> ## meta-balena-2.114.14
> ### (2023-04-27)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.10.8 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.10.8
>> #### (2023-04-26)
>> 
>> * Fix service comparison when creating component steps [Felipe Lalanne]
>> * Create tests with recovery from #1576 [Felipe Lalanne]
>> * Skip updateMetadata step if there are network changes [Felipe Lalanne]
>> * Add replication of issue using unit tests [Felipe Lalanne]
>> * Add integration tests for state-engine [Felipe Lalanne]
>> * Do not pass auth to images with no registry [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.13
## (2023-04-27)


<details>
<summary> Update layers/meta-balena to 90dd8d13b6e4015fa4fb8a3407ddf37eab443cd6 [Renovate Bot] </summary>

> ## meta-balena-2.114.13
> ### (2023-04-27)
> 
> * hostapp-update-hooks: use unsafe fatrw copy for bootfiles [Alex Gonzalez]
> * balena-config-vars: introduce unsafe fatrw copy [Alex Gonzalez]
> 

</details>

# v2.114.12+rev1
## (2023-04-27)


<details>
<summary> Update contracts to 6c6ed28d459bc48102a69cdf0850d2eb4c778ce7 [Renovate Bot] </summary>

> ## contracts-2.0.58
> ### (2023-04-27)
> 
> * jetson-agx-orin-devkit: Mention the RAM configuration in the device name [Alexandru Costache]
> 

</details>

# v2.114.12
## (2023-04-26)


<details>
<summary> Update layers/meta-balena to 0396b07b2119b2c1a3cdf2bbd107e08de2110671 [Renovate Bot] </summary>

> ## meta-balena-2.114.12
> ### (2023-04-26)
> 
> * classes: kernel-balena: force recompilation if signing variables change [Alex Gonzalez]
> * balena-keys: make tasks depends on signing variables [Alex Gonzalez]
> * classes: sign: make signing task depends on signing variables [Alex Gonzalez]
> 

</details>

# v2.114.11
## (2023-04-24)


<details>
<summary> Update layers/meta-balena to 945c6af54ac4f637418ec812747e4fe4e43e8844 [Renovate Bot] </summary>

> ## meta-balena-2.114.11
> ### (2023-04-24)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.35 [Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.35
>> #### (2023-04-24)
>> 
>> * Update libnetwork to fix port binding issue [Leandro Motta Barros]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.10
## (2023-04-24)


<details>
<summary> Update layers/meta-balena to 6f38c16dea7e006ee20b90a089574505fbce4a25 [Renovate Bot] </summary>

> ## meta-balena-2.114.10
> ### (2023-04-24)
> 
> * mkfs-hostapp-native: Update base image in Dockerfile [Alexandru Costache]
> 

</details>

# v2.114.9+rev1
## (2023-04-24)

* Update meta-freescale submodule to latest dunfell branch [Florin Sarbu]

# v2.114.9
## (2023-04-22)


<details>
<summary> Update layers/meta-balena to e2663a747325b2cb71476fde889244ad424ec8a4 [Renovate Bot] </summary>

> ## meta-balena-2.114.9
> ### (2023-04-22)
> 
> * tests: os: configure to use installer's migrator [Alex Gonzalez]
> * test: os: add installer migration test [Alex Gonzalez]
> 

</details>

# v2.114.8
## (2023-04-22)


<details>
<summary> Update layers/meta-balena to f7fe9a9bb773aa19cee244ab6f1b275ff182d40d [Renovate Bot] </summary>

> ## meta-balena-2.114.8
> ### (2023-04-22)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.10.7 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.10.7
>> #### (2023-04-21)
>> 
>> * Remove safeStateClone function [Felipe Lalanne]
>> * Get rid of targetVolatile in app manager [Felipe Lalanne]
>> * Make pausingApply a private member of device-state [Felipe Lalanne]
>> * Simplify doRestart and doPurge actions [Felipe Lalanne]
>> * Fix network appUuid inference in local mode [Felipe Lalanne]
>> * Get image name from DB when getting the app current state [Felipe Lalanne]
>> * Improve net alias comparison to prevent unwanted restarts [Felipe Lalanne]
>> * Exclude containerId from service network aliases [Felipe Lalanne]
>> * Skip image delete when applying intermediate state [Felipe Lalanne]
>> * Make local mode image management work as in cloud mode [Felipe Lalanne]
>> * Remove ignoreImages argument from getRequiredSteps [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.7+rev1
## (2023-04-22)


<details>
<summary> Update balena-yocto-scripts to 34c8434ffcaeeeb14853082bbf2b4ecc5e0ec769 [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.27
> ### (2023-04-21)
> 
> * barys: fix removal of equals sign from argval [Joseph Kogut]
> 

</details>

# v2.114.7
## (2023-04-20)


<details>
<summary> Update layers/meta-balena to f2637a0d4cf774ed903613dd058ff9db037ad23e [Renovate Bot] </summary>

> ## meta-balena-2.114.7
> ### (2023-04-20)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.10.6 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.10.6
>> #### (2023-04-20)
>> 
>> * Do not restart balena-hostname on rename [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.10.5
>> #### (2023-04-13)
>> 
>> * Remove anonymous build volume from Dockerfile [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.6
## (2023-04-20)


<details>
<summary> Update layers/meta-balena to ac3e9193544d0bc3188473f725e3d88495caed75 [Renovate Bot] </summary>

> ## meta-balena-2.114.6
> ### (2023-04-20)
> 
> * Update db and dbx hashes during HUP when secure boot is enabled [Michal Toman]
> * balena-db-hashes: ship both db and dbx updates [Michal Toman]
> * Use hashes instead of certificates for secure boot image validation [Michal Toman]
> 

</details>

# v2.114.5
## (2023-04-19)


<details>
<summary> Update layers/meta-balena to cca4a5e7e9523bbe5892af3846ff8b3f03d6c749 [Renovate Bot] </summary>

> ## meta-balena-2.114.5
> ### (2023-04-19)
> 
> * Ship separate GRUB images for secure boot [Michal Toman]
> 

</details>

# v2.114.4
## (2023-04-18)


<details>
<summary> Update layers/meta-balena to 1264f58c432b7d87523a59ff27e246c2d6a3f903 [Renovate Bot] </summary>

> ## meta-balena-2.114.4
> ### (2023-04-18)
> 
> * initedscripts: recovery: do not use strings for timeout [Alex Gonzalez]
> * resin-init-flasher: limit boot device identification to booting disk [Alex Gonzalez]
> * resin-init-flasher: add verbose copy of migration log [Alex Gonzalez]
> * resin-init-flasher: fix EFI installation for multiple disks [Alex Gonzalez]
> * initrdscripts: migrate: correctly identify boot device [Alex Gonzalez]
> * distro: balena-os: update GRUB key id for signature [Alex Gonzalez]
> 

</details>

# v2.114.3+rev1
## (2023-04-12)


<details>
<summary> Update balena-yocto-scripts to 66e817cc08c391f06d0cf16dded7e6cf2082d0ca [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.26
> ### (2023-04-12)
> 
> * balena-lib: Do not return error if no balena user token is available [Alex Gonzalez]
> 

</details>

# v2.114.3
## (2023-04-12)


<details>
<summary> Update layers/meta-balena to 9197a215577fd82110fc3c0a863a25fa9ec3cfcc [Renovate Bot] </summary>

> ## meta-balena-2.114.3
> ### (2023-04-12)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.10.4 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.10.4
>> #### (2023-04-10)
>> 
>> * Log uncaught promise exceptions on the app entry [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.10.3
>> #### (2023-04-10)
>> 
>> * Fix assertion error in restart-service [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.2
## (2023-04-12)


<details>
<summary> Update layers/meta-balena to af7446b3723221a5dbaa6e979c57e305d481f2d3 [Renovate Bot] </summary>

> ## meta-balena-2.114.2
> ### (2023-04-12)
> 
> * tests: cloud: convert ssh tunneling to test [rcooke-warwick]
> * tests: hup: convert ssh tunneling to test [rcooke-warwick]
> * tests: os: convert ssh tunneling to test [rcooke-warwick]
> * tests: cloud: check engine+sv ok in suite [rcooke-warwick]
> * tests: os: check engine+sv ok in suite [rcooke-warwick]
> * tests:cloud: convert initial SSH attempt into test [rcooke-warwick]
> * tests: hup: convert initial SSH attempt into test [rcooke-warwick]
> * tests: os: convert initial SSH attempt into test [rcooke-warwick]
> 

</details>

# v2.114.1
## (2023-04-07)


<details>
<summary> Update layers/meta-balena to aa8a58d761c11e9ed875d78e74f6838cb4e2ff02 [Renovate Bot] </summary>

> ## meta-balena-2.114.1
> ### (2023-04-07)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.10.2 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.10.2
>> #### (2023-04-07)
>> 
>> * backends: Add Jetson Orin NX custom device-tree support [Alexandru Costache]
>> 
> 
> </details>
> 
> 

</details>

# v2.114.0+rev1
## (2023-04-07)


<details>
<summary> Update contracts to 777cd35ffb8bebb2a9d8a2ec6b88a45b2c937193 [Renovate Bot] </summary>

> ## contracts-2.0.57
> ### (2023-04-07)
> 
> * debian/ubuntu jetson-orin-nx-xavier-nx-devkit: Add distro configs [Alexandru Costache]
> * Orin NX: Update flashing steps [Alexandru Costache]
> 

</details>

# v2.114.0
## (2023-04-07)


<details>
<summary> Update layers/meta-balena to 3f0e4743516442227387bb9fc55d97fdf7d57a12 [Renovate Bot] </summary>

> ## meta-balena-2.114.0
> ### (2023-04-07)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.10.1 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.10.1
>> #### (2023-04-07)
>> 
>> * Use dbus-send to get current boot block device instead of fdisk [Christina Ying Wang]
>> 
>> ### balena-supervisor-14.10.0
>> #### (2023-03-28)
>> 
>> * Mount boot partition into container on Supervisor start [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v2.113.35
## (2023-04-05)


<details>
<summary> Update layers/meta-balena to e2c8c03322c0321c77d28f9691438876c097eacf [Renovate Bot] </summary>

> ## meta-balena-2.113.35
> ### (2023-04-05)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.34 [Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.34
>> #### (2023-04-05)
>> 
>> * Update librsync-go to v0.8.5, circbuf to v0.1.3 [Leandro Motta Barros]
>> 
> 
> </details>
> 
> 

</details>

# v2.113.34
## (2023-04-05)


<details>
<summary> Update layers/meta-balena to c2d483b3e07138f6b0f34cd2b32c916133a5929d [Renovate Bot] </summary>

> ## meta-balena-2.113.34
> ### (2023-04-04)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 5785e44 [Renovate Bot] </summary>
> 
>> ### leviathan-2.24.1
>> #### (2023-04-04)
>> 
>> * Deprecate worker release env var (again) [Kyle Harding]
>> 
>> ### leviathan-2.24.0
>> #### (2023-04-03)
>> 
>> * minor: Add Leviathan Test Helpers [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.23.6
>> #### (2023-04-01)
>> 
>> * patch: Output final-result in the end [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.23.5
>> #### (2023-04-01)
>> 
>> * update default worker version [rcooke-warwick]
>> 
>> ### leviathan-2.23.4
>> #### (2023-03-29)
>> 
>> * swtpm: store state in tmpfs [Joseph Kogut]
>> 
>> ### leviathan-2.23.3
>> #### (2023-03-29)
>> 
>> * Update core/contracts digest to fa51fae [Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v2.113.33
## (2023-04-04)


<details>
<summary> Update layers/meta-balena to 98b6efa43d3d83df72b49b4caed6ade5b5326fa9 [Renovate Bot] </summary>

> ## meta-balena-2.113.33
> ### (2023-03-28)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to e5dcbae [Renovate Bot] </summary>
> 
>> ### leviathan-2.23.2
>> #### (2023-03-28)
>> 
>> * patch: Update path to balena-io/renovate-config [Kyle Harding]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.113.32
> ### (2023-03-28)
> 
> * renovate: Inherit automerge settings from org [Kyle Harding]
> 

</details>

# v2.113.31+rev1
## (2023-04-04)


<details>
<summary> Update contracts to a7fa4ca620414f2a2742210c5f97e0c207fa660b [Renovate Bot] </summary>

> ## contracts-2.0.56
> ### (2023-04-04)
> 
> * jetson-orin-nx-xavier-nx-devkit: Add contract for device type [Alexandru Costache]
> 
> ## contracts-2.0.55
> ### (2023-03-29)
> 
> * iot-gate-imx8plus: Update provisioning instructions [Alexandru]
> 

</details>

# v2.113.31
## (2023-03-28)


<details>
<summary> Update layers/meta-balena to c06fe0336f8582acf95c0615c48deafd4bed2731 [Renovate Bot] </summary>

> ## meta-balena-2.113.31
> ### (2023-03-28)
> 
> * Don't create core dumps in containers by default [Leandro Motta Barros]
> * Make sure balenaEngine owns the container cgroups [Leandro Motta Barros]
> 

</details>

# v2.113.30
## (2023-03-28)


<details>
<summary> Update layers/meta-balena to 761194320a6d4ddbc16802ee615d9845c0318d3c [Renovate Bot] </summary>

> ## meta-balena-2.113.30
> ### (2023-03-27)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.33 [Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.33
>> #### (2023-03-27)
>> 
>> * Add integration tests for balena's "delta on load" [Leandro Motta Barros]
>> * Simplify and improve delta error handling [Leandro Motta Barros]
>> * Refactor the xfer portions of delta [Leandro Motta Barros]
>> * Refactor the distribution portions of delta [Leandro Motta Barros]
>> 
> 
> </details>
> 
> 

</details>

# v2.113.29
## (2023-03-27)


<details>
<summary> Update layers/meta-balena to 5841b817cd3a0f2ffc063e586b7ed215655afb1c [Renovate Bot] </summary>

> ## meta-balena-2.113.29
> ### (2023-03-27)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.9.8 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.9.8
>> #### (2023-03-27)
>> 
>> * Revert "Use multi-arch in dockerfile" [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v2.113.28
## (2023-03-27)


<details>
<summary> Update layers/meta-balena to 30a8878dc207e4b9a8654ee715d36440e8a1a5d0 [Renovate Bot] </summary>

> ## meta-balena-2.113.28
> ### (2023-03-27)
> 
> * README: modify migration documentation to match module [Alex Gonzalez]
> 

</details>

# v2.113.27
## (2023-03-24)


<details>
<summary> Update layers/meta-balena to ead4a8fb7c11d565ca2be168b2bf33a69f1bc7f6 [Renovate Bot] </summary>

> ## meta-balena-2.113.27
> ### (2023-03-24)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.9.7 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.9.7
>> #### (2023-03-23)
>> 
>> * Add missing log backend field assignment in logger init [Christina Ying Wang]
>> 
>> ### balena-supervisor-14.9.6
>> #### (2023-03-23)
>> 
>> * Update deploy-to-balena action to 0.26.2 [Felipe Lalanne]
>> * Use multi-arch in dockerfile [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.9.5
>> #### (2023-03-20)
>> 
>> * Use log endpoint subdomain if it exists in config.json [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v2.113.26
## (2023-03-24)


<details>
<summary> Update layers/meta-balena to 0e8423f4307efd9d85ee413981e95112242ff9d5 [Renovate Bot] </summary>

> ## meta-balena-2.113.26
> ### (2023-03-23)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.32 [Renovate Bot] </summary>
> 
>> ### balena-engine-20.10.32
>> #### (2023-03-21)
>> 
>> * Installer: Make the script POSIX-compliant [Leandro Motta Barros]
>> * Installer: Improve handling of su/sudo [Leandro Motta Barros]
>> * Installer: Improve checking for dependencies [Leandro Motta Barros]
>> * Installer: remove support for the 386 architecture [Leandro Motta Barros]
>> * Remove the installation script from docs/ [Leandro Motta Barros]
>> 
>> ### balena-engine-20.10.31
>> #### (2023-03-20)
>> 
>> * Remove references to deprecated build targets [Kyle Harding]
>> * Revert "Cross-build the dynbinary target" [Kyle Harding]
>> 
>> ### balena-engine-20.10.30
>> #### (2023-03-13)
>> 
>> * Fix typos in the masterclass docs [Leandro Motta Barros]
>> * patch: Migrate balenaEngine Debugging docs from masterclass [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### balena-engine-20.10.29
>> #### (2023-02-20)
>> 
>> * Rename test functions for better clarity [Leandro Motta Barros]
>> * Add test case for the delta image store [Leandro Motta Barros]
>> * Add dev-focused docs on some balenaEngine features [Leandro Motta Barros]
>> * Simplify test code by using new std lib function [Leandro Motta Barros]
>> * Set the delta image store, fix delta-based HUPs [Leandro Motta Barros]
>> 
>> ### balena-engine-20.10.28
>> #### (2023-02-20)
>> 
>> * Disable builds for linux/386 [Leandro Motta Barros]
>> 
>> ### balena-engine-20.10.27
>> #### (2023-02-07)
>> 
>> * Merge upstream v20.10.17 [Leandro Motta Barros]
>> 
> 
> </details>
> 
> 

</details>

# v2.113.25
## (2023-03-23)


<details>
<summary> Update layers/meta-balena to 71c0d9581c2d5285b91c66675317edbcbb7b8ef9 [Renovate Bot] </summary>

> ## meta-balena-2.113.25
> ### (2023-03-23)
> 
> * kernel-balena: Include NFS V2, V3 and V4 client and server modules [Alexandru Costache]
> 
> ## meta-balena-2.113.24
> ### (2023-03-22)
> 
> * dunfell+: remove obsolete systemd patch [Joseph Kogut]
> * plymouth: replace duplicated patches w/ shared drop-ins [Joseph Kogut]
> * systemd: mask systemd-getty-generator instead of patching [Joseph Kogut]
> * systemd: replace duplicated patch w/ shared drop-ins [Joseph Kogut]
> 
> ## meta-balena-2.113.23
> ### (2023-03-22)
> 
> * pyro/sumo: initrdscripts: fix migrate module for older Yocto versions [Alex Gonzalez]
> * networkmanager: do not update to latest version in sumo [Alex Gonzalez]
> 
> ## meta-balena-2.113.22
> ### (2023-03-21)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to ad4f908 [Renovate Bot] </summary>
> 
>> ### leviathan-2.23.1
>> #### (2023-03-14)
>> 
>> * compose: qemu: add FLASHER_SECUREBOOT var [Joseph Kogut]
>> * swtpm: fix abort on exit [Joseph Kogut]
>> 
> 
> </details>
> 
> 

</details>

# v2.113.21
## (2023-03-21)


<details>
<summary> Update layers/meta-balena to 7fc00f6017dbc346bff72c54b33e6f77f7924413 [Renovate Bot] </summary>

> ## meta-balena-2.113.21
> ### (2023-03-20)
> 
> * tests: os: secureboot: add integrity checks [Joseph Kogut]
> * tests: configure flasher secure boot opt-in [Joseph Kogut]
> 
> ## meta-balena-2.113.20
> ### (2023-03-20)
> 
> * tests: os: disable unwrapping [Joseph Kogut]
> * tests: hup: disable unwrapping [Joseph Kogut]
> * tests: cloud: disable unwrapping [Joseph Kogut]
> 
> ## meta-balena-2.113.19
> ### (2023-03-20)
> 
> * resin-u-boot.bbclass: Default to u-boot Kconfig support [Florin Sarbu]
> 
> ## meta-balena-2.113.18
> ### (2023-03-16)
> 
> * Enable CI for external contributions from forks [Kyle Harding]
> 
> ## meta-balena-2.113.17
> ### (2023-03-16)
> 
> * Removed links to hub [Ryan H]
> 
> ## meta-balena-2.113.16
> ### (2023-03-16)
> 
> * balena-image-flasher: Default image type to balenaos-img [Florin Sarbu]
> 
> ## meta-balena-2.113.15
> ### (2023-03-16)
> 
> * resin-u-boot.bbclass: Replace static patch resin-specific-env-integration-kconfig.patch [Florin Sarbu]
> 
> ## meta-balena-2.113.14
> ### (2023-03-15)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.9.4 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.9.4
>> #### (2023-03-13)
>> 
>> * Skip pin device step if release was deleted [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.9.3
>> #### (2023-03-10)
>> 
>> * Use single-arch in dockerfile [Felipe Lalanne]
>> 
>> ### balena-supervisor-14.9.2
>> #### (2023-03-02)
>> 
>> * Replace BALENA-FIREWALL rule in INPUT chain instead of flushing [Christina Ying Wang]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.113.13
> ### (2023-03-15)
> 
> * update-balena-supervisor: use API request helper [Alex Gonzalez]
> * os-helpers: add test for os-helpers-api [Alex Gonzalez]
> * os-helpers: add os-helpers-api [Alex Gonzalez]
> 
> ## meta-balena-2.113.12
> ### (2023-03-14)
> 
> * Remove a bad check in Internet connection sharing test [Zahari Petkov]
> 
> ## meta-balena-2.113.11
> ### (2023-03-14)
> 
> * peak: Ship signed module when signing is enabled [Michal Toman]
> 
> ## meta-balena-2.113.10
> ### (2023-03-09)
> 
> * patch: Add balenaOS debugging docs [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-2.113.9
> ### (2023-03-09)
> 
> * flasher: fix installation when in user mode w/ sb disabled [Joseph Kogut]
> 
> ## meta-balena-2.113.8
> ### (2023-03-08)
> 
> * fix ip for dummy interface to avoid ip conflicts [rcooke-warwick]
> * tests: os: NetworkManager iptables rules test for Internet sharing [Zahari Petkov]
> 
> ## meta-balena-2.113.7
> ### (2023-03-07)
> 
> * conf: distro: balena-os: use lower case for signing key names [Alex Gonzalez]
> 
> ## meta-balena-2.113.6
> ### (2023-03-07)
> 
> * recipes-core/images: Ensure redsocks sample files are deployed [Alexandru Costache]
> 
> ## meta-balena-2.113.5
> ### (2023-03-07)
> 
> * image-balena.bbclass: deploy grub-conf before building the boot partition [Michal Toman]
> 
> ## meta-balena-2.113.4
> ### (2023-03-03)
> 
> * balena-keys: do not ship certificates in DER format [Michal Toman]
> 
> ## meta-balena-2.113.3
> ### (2023-03-02)
> 
> * balena-units-conf: launch os-config on config changes [Alex Gonzalez]
> 
> ## meta-balena-2.113.2
> ### (2023-03-02)
> 
> * Refer to balenaEngine by its full name [Leandro Motta Barros]
> 
> ## meta-balena-2.113.1
> ### (2023-02-28)
> 
> * os-helpers-fs: formatting and fixing lint warning [Alex Gonzalez]
> * os-helpers-fs: fix check for media attached [Alex Gonzalez]
> * initrdscripts: migrate: use du instead of wc to calculate byte sizes [Alex Gonzalez]
> 
> ## meta-balena-2.113.0
> ### (2023-02-25)
> 
> * resin-init-flasher: use logging helper [Alex Gonzalez]
> * resin-init-flasher: replace shutdown for reboot in case of migration [Alex Gonzalez]
> * README: add installer section [Alex Gonzalez]
> * initrdscripts: Add migration module [Alex Gonzalez]
> * integration layers: use `android-tools` from Yocto Dunfell and before [Alex Gonzalez]
> * resin-init-flasher: comply with recovery mode [Alex Gonzalez]
> * initrdscritps: Move moving /run mountpoint from rootfs to migrate module [Alex Gonzalez]
> * initrdscripts: add recovery module [Alex Gonzalez]
> 
> ## meta-balena-2.112.15
> ### (2023-02-24)
> 
> * os-helpers-fs: add dependency on util-linux fdisk [Alex Gonzalez]
> 

</details>

# v2.112.14+rev4
## (2023-03-20)


<details>
<summary> Update balena-yocto-scripts to 93f94ff88593966c1f417861b235e729d5192ba6 [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.25
> ### (2023-03-01)
> 
> * Dockerfile: yocto-build-env: update balenaCLI to 14.5.15 [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.19.24
> ### (2023-02-28)
> 
> * balena-api: ignore quotes from API replies [Alex Gonzalez]
> 

</details>

# v2.112.14+rev3
## (2023-03-20)


<details>
<summary> Update contracts to 0ff4f419b4467349d7cb1d1202b580004067664c [Renovate Bot] </summary>

> ## contracts-2.0.54
> ### (2023-03-16)
> 
> * patch: Remove CircleCI in favor of Flowzone [Vipul Gupta (@vipulgupta2048)]
> 
> ## contracts-2.0.53
> ### (2023-03-16)
> 
> * patch: Fix fluid tags for revpi-core-3 [Vipul Gupta (@vipulgupta2048)]
> 
> ## contracts-2.0.52
> ### (2023-03-16)
> 
> * patch: Fix punctuation in partials [Vipul Gupta (@vipulgupta2048)]
> * patch: Fix spelling of eMMC [Vipul Gupta (@vipulgupta2048)]
> * patch: Fix spelling of while [Vipul Gupta (@vipulgupta2048)]
> 
> ## contracts-2.0.51
> ### (2023-02-24)
> 
> * node: do not set unsafe-perm with npm 9 and newer [Michal Toman]
> 

</details>

# v2.112.14+rev2
## (2023-03-18)

* balena-image-flasher: Remove kernel from boot partition [Alexandru Costache]

# v2.112.14+rev1
## (2023-03-16)

* Prevent duplicate CI workflow executions [Kyle Harding]
* trigger deploy builds on multi-digit revisions too [Alex Gonzalez]

# v2.112.14
## (2023-02-22)


<details>
<summary> Update layers/meta-balena to 80ca81f9e4ec9d4b2e4d21bc1cf12bd59220be5a [Renovate Bot] </summary>

> ## meta-balena-2.112.14
> ### (2023-02-22)
> 
> * balena-config-vars: Remove dependency on fatrw [Alex Gonzalez]
> * balena-config-vars: split in two packages [Alex Gonzalez]
> * Add raid support based on machine features [Alex Gonzalez]
> * packagegroup-resin: add resin-device-progress dependency [Alex Gonzalez]
> * resin-init-flasher: remove device-register and device-progress dependencies [Alex Gonzalez]
> * resin-init-flasher: reduce dependencies [Alex Gonzalez]
> * os-helpers-fs: replace inform with info helper [Alex Gonzalez]
> * resin-init-flasher: Build time check on INTERNAL_DEVICE_KERNEL only for flasher device types [Alex Gonzalez]
> * resin-init-flasher: wait for the by-label links to be created [Alex Gonzalez]
> 
> ## meta-balena-2.112.13
> ### (2023-02-22)
> 
> * recipes-bsp/u-boot: Disable saveenv shell command [Alexandru Costache]
> * Update tests/leviathan digest to 771bac8 [Renovate Bot]
> 

</details>

# v2.112.12+rev4
## (2023-02-22)


<details>
<summary> Update contracts to 7e5420c232e35b678f2138d9878f1d1fc921b1cf [Renovate Bot] </summary>

> ## contracts-2.0.50
> ### (2023-02-22)
> 
> * hw.device-type: Rename radxaFlash protocol to usbMassStorage [Alexandru Costache]
> 

</details>

# v2.112.12+rev3
## (2023-02-22)


<details>
<summary> Update contracts to 6acab7c69f61f6660fe5fa41ccfd617281442fb3 [Renovate Bot] </summary>

> ## contracts-2.0.49
> ### (2023-02-22)
> 
> * patch: Fix spelling for eMMC in Radxa-zero contract [Vipul Gupta (@vipulgupta2048)]
> 
> ## contracts-2.0.48
> ### (2023-02-22)
> 
> * hw.device-type: Various fixes [Alexandru Costache]
> 

</details>

# v2.112.12+rev2
## (2023-02-21)

* Update CI workflow to allow external contributions [Kyle Harding]

# v2.112.12+rev1
## (2023-02-21)


<details>
<summary> Update contracts to f32bce95ef31a6890812fbcf8f403a3ac2df95fd [Renovate Bot] </summary>

> ## contracts-2.0.47
> ### (2023-02-21)
> 
> * patch: Add docs to contracts for instructions partials [Vipul Gupta (@vipulgupta2048)]
> 

</details>

# v2.112.12
## (2023-02-21)


<details>
<summary> Update layers/meta-balena to 2e4f0c9530e0c8ea71b52a6e6a4f12fd01f1643b [Renovate Bot] </summary>

> ## meta-balena-2.112.12
> ### (2023-02-20)
> 
> * os-helpers-fs: get_internal_device() skip disks w/out media [Joseph Kogut]
> 

</details>

# v2.112.11
## (2023-02-20)


<details>
<summary> Update layers/meta-balena to d21da1fc034f4e0b09a457d0ed5eda47d0a18e13 [Renovate Bot] </summary>

> ## meta-balena-2.112.11
> ### (2023-02-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 84c2b96 [Renovate Bot] </summary>
> 
>> ### leviathan-2.22.0
>> #### (2023-02-20)
>> 
>> * Update core/contracts digest to 93ba80c [Renovate Bot]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.112.10
> ### (2023-02-20)
> 
> * tests: os: secureboot: skip if system is not locked down [Joseph Kogut]
> 
> ## meta-balena-2.112.9
> ### (2023-02-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 8a7bdcc [Renovate Bot] </summary>
> 
>> ### leviathan-2.21.0
>> #### (2023-02-20)
>> 
>> * Update core/contracts digest to 103037c [Renovate Bot]
>> 
>> ### leviathan-2.20.1
>> #### (2023-02-20)
>> 
>> * client: throw errors instead of blanket handling [Joseph Kogut]
>> 
> 
> </details>
> 
> 

</details>

# v2.112.8+rev2
## (2023-02-20)


<details>
<summary> Update contracts to 93ba80ca1ffeced474d0567cc58703cdbeb629d5 [Renovate Bot] </summary>

> ## contracts-2.0.46
> ### (2023-02-20)
> 
> * <owa5X logo> Updated owa5X logo. [Alvaro Guzman]
> 

</details>

# v2.112.8+rev1
## (2023-02-18)


<details>
<summary> Update contracts to 103037ca9624070c01ed388e8fd425bef609e924 [Renovate Bot] </summary>

> ## contracts-2.0.45
> ### (2023-02-18)
> 
> * Add node v19.6.1 v18.14.1 v16.19.1 and v14.21.3 [Trong Nghia Nguyen]
> 

</details>

# v2.112.8
## (2023-02-17)


<details>
<summary> Update layers/meta-balena to 70d37200e8af95b6a784ead0682708c7e7f3acfb [Renovate Bot] </summary>

> ## meta-balena-2.112.8
> ### (2023-02-17)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.9.1 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.9.1
>> #### (2023-02-15)
>> 
>> * Always lower case the cpu id to avoid bouncing between casing when reporting [Pagan Gazzard]
>> 
> 
> </details>
> 
> 

</details>

# v2.112.7
## (2023-02-16)


<details>
<summary> Update layers/meta-balena to 9fdf1011b4061ed579c71dfb58f22a97f904a50b [Renovate Bot] </summary>

> ## meta-balena-2.112.7
> ### (2023-02-16)
> 
> * renovate: Only consider github releases when bumping engine [Kyle Harding]
> 

</details>

# v2.112.6
## (2023-02-16)


<details>
<summary> Update layers/meta-balena to fd42070393600c11ae162b35f126b2632c3bb694 [Renovate Bot] </summary>

> ## meta-balena-2.112.6
> ### (2023-02-16)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 92cb71a [Renovate Bot] </summary>
> 
>> ### leviathan-2.20.0
>> #### (2023-02-16)
>> 
>> * Update core/contracts digest to 9b8811f [Renovate Bot]
>> 
>> ### leviathan-2.19.2
>> #### (2023-02-15)
>> 
>> * patch: Improve Getting Started instructions [Vipul Gupta (@vipulgupta2048)]
>> 
> 
> </details>
> 
> 

</details>

# v2.112.5
## (2023-02-16)


<details>
<summary> Update layers/meta-balena to beb261875db907bcfa9ad8604100860c362d9ebe [Renovate Bot] </summary>

> ## meta-balena-2.112.5
> ### (2023-02-16)
> 
> * grub: Add chain module to support multiboot [Alex Gonzalez]
> 

</details>

# v2.112.4+rev1
## (2023-02-16)


<details>
<summary> Update contracts to 9b8811faee63c0884f367537d3411a8d70f0fcd0 [Renovate Bot] </summary>

> ## contracts-2.0.44
> ### (2023-02-16)
> 
> * Add Golang v1.20.1 and v1.19.6 [Trong Nghia Nguyen]
> 

</details>

# v2.112.4
## (2023-02-15)


<details>
<summary> Update layers/meta-balena to e9e5601e6bb0c4ee4ab51094714f88ce074b4b09 [Renovate Bot] </summary>

> ## meta-balena-2.112.4
> ### (2023-02-15)
> 
> * Update backports with current 2.102.x [BalenaCI github workflow]
> 
> ## meta-balena-2.112.3
> ### (2023-02-15)
> 
> * workflows: update-backports: remove skipping tests [Alex Gonzalez]
> 
> ## meta-balena-2.112.2
> ### (2023-02-15)
> 
> * workflows: add update-backports [Alex Gonzalez]
> 

</details>

# v2.112.1
## (2023-02-15)


<details>
<summary> Update layers/meta-balena to dcef4ce75f4f77bdcf941d0c095487bc4bc128f4 [Renovate Bot] </summary>

> ## meta-balena-2.112.1
> ### (2023-02-15)
> 
> * Update aufs5 kernel patches for 5.10 versions [Florin Sarbu]
> 

</details>

# v2.112.0
## (2023-02-14)


<details>
<summary> Update layers/meta-balena to 7cc56305880ded60850c3440840dcdba823bd179 [Renovate Bot] </summary>

> ## meta-balena-2.112.0
> ### (2023-02-14)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.9.0 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.9.0
>> #### (2023-02-14)
>> 
>> * Find and remove duplicate networks [Felipe Lalanne]
>> * Reference networks by Id instead of by name [Felipe Lalanne]
>> 
> 
> </details>
> 
> 

</details>

# v2.111.4
## (2023-02-14)


<details>
<summary> Update layers/meta-balena to b48ce7abc1eb2506eb81ebbb18a1c4b90e55c4d4 [Renovate Bot] </summary>

> ## meta-balena-2.111.4
> ### (2023-02-14)
> 
> * tests: hup: fix flashing for tx2 [rcooke-warwick]
> 

</details>

# v2.111.3
## (2023-02-14)


<details>
<summary> Update layers/meta-balena to a1621d4de1730a4f943f758b7fd7896d870ef9f7 [Renovate Bot] </summary>

> ## meta-balena-2.111.3
> ### (2023-02-14)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 975e8ca [Renovate Bot] </summary>
> 
>> ### leviathan-2.19.1
>> #### (2023-02-14)
>> 
>> * docker-compose: qemu: remove dep on swtpm [Joseph Kogut]
>> 
> 
> </details>
> 
> 

</details>

# v2.111.2
## (2023-02-13)


<details>
<summary> Update layers/meta-balena to 3e652503831c517ed60bc838c250d2910f2de8fe [Renovate Bot] </summary>

> ## meta-balena-2.111.2
> ### (2023-02-13)
> 
> * docs: add section for sb/fde opt-in [Joseph Kogut]
> 

</details>

# v2.111.1
## (2023-02-13)


<details>
<summary> Update layers/meta-balena to ad77fa3dacfa32044deb80c2266e3c2d8e1e13dd [Renovate Bot] </summary>

> ## meta-balena-2.111.1
> ### (2023-02-13)
> 
> * resin-init-flasher: do not report progress if unprovisioned [Alex Gonzalez]
> * resin-init-flasher: check splash configuration exists before copying [Alex Gonzalez]
> * resin-init-flasher: Move configuration data definitions to config file [Alex Gonzalez]
> 

</details>

# v2.111.0
## (2023-02-11)


<details>
<summary> Update layers/meta-balena to 18d3baaee23803f2b15e45c1ce3b1446e7a87eb1 [Renovate Bot] </summary>

> ## meta-balena-2.111.0
> ### (2023-02-11)
> 
> 
> <details>
> <summary> Update balena-supervisor to v14.8.0 [Renovate Bot] </summary>
> 
>> ### balena-supervisor-14.8.0
>> #### (2023-02-10)
>> 
>> * Remove dependent devices content in codebase [Christina Ying Wang]
>> 
> 
> </details>
> 
> 

</details>

# v2.110.4
## (2023-02-10)


<details>
<summary> Update layers/meta-balena to 152fe5b0fde438279bf0bc05e8f51d2cafb28fc0 [Renovate Bot] </summary>

> ## meta-balena-2.110.4
> ### (2023-02-10)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 589449d [Renovate Bot] </summary>
> 
>> ### leviathan-2.19.0
>> #### (2023-02-10)
>> 
>> * Update core/contracts digest to 35f4223 [Renovate Bot]
>> 
> 
> </details>
> 
> 

</details>

# v2.110.3+rev1
## (2023-02-10)


<details>
<summary> Update contracts to 35f42232b2c24e9a43c4b0e171f9644b1b12a686 [Renovate Bot] </summary>

> ## contracts-2.0.43
> ### (2023-02-10)
> 
> * Add Fedora 37 (latest) and 38 [Trong Nghia Nguyen]
> * Add Python v3.11.2 and v3.10.10 [Trong Nghia Nguyen]
> 

</details>

# v2.110.3
## (2023-02-09)


<details>
<summary> Update layers/meta-balena to 2c4c90350f1748a5b8d11441d84023c65069f01d [Renovate Bot] </summary>

> ## meta-balena-2.110.3
> ### (2023-02-09)
> 
> * os-helpers: remove shebangs as these are not meant to be executed [Alex Gonzalez]
> * resindataexpander: Fix formatting [Alex Gonzalez]
> * resin-init-flasher: Extract code that resolved internal device [Alex Gonzalez]
> * os-helpers-fs: Add shared code from resin-init-flasher [Alex Gonzalez]
> * resin-init-flasher: remove unused variable [Alex Gonzalez]
> * resin-init-flasher: Use the default for the external boot partition mount [Alex Gonzalez]
> * resin-init-flasher: search for images to copy instead of hardcoding paths [Alex Gonzalez]
> * resin-init-flasher: Do not  hardcode the path to the internal boot device [Alex Gonzalez]
> * resin-init-flasher: remove systemd dependency [Alex Gonzalez]
> * resin-init-flasher: Do not hardcode path to the raw image [Alex Gonzalez]
> * initrdscript: prepare: expose path to initramfs logs [Alex Gonzalez]
> * initrdscript: resindataexpander: skip for flasher images [Alex Gonzalez]
> * docs: add initramfs overview [Alex Gonzalez]
> 
> ## meta-balena-2.110.2
> ### (2023-02-07)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4f63a2d [Renovate Bot] </summary>
> 
>> ### leviathan-2.18.1
>> #### (2023-02-07)
>> 
>> * patch: Automate docs deployment with Flowzone [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.18.0
>> #### (2023-02-07)
>> 
>> * Update core/contracts digest to 7797750 [Renovate Bot]
>> 
>> ### leviathan-2.17.6
>> #### (2023-02-07)
>> 
>> * patch: Update client lockfile [Vipul Gupta (@vipulgupta2048)]
>> * patch: Update core lockfile [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.17.5
>> #### (2023-02-06)
>> 
>> * patch: Update core dependencies [Vipul Gupta (@vipulgupta2048)]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.110.1
> ### (2023-02-07)
> 
> * renovate: Include to and from versions for supervisor and engine [Kyle Harding]
> 
> ## meta-balena-2.110.0
> ### (2023-02-07)
> 
> * Update balena-supervisor to v14.7.1 [Renovate Bot]
> 
> ## meta-balena-2.109.2
> ### (2023-02-07)
> 
> * efitools: backport patch to fix build failure [Joseph Kogut]
> * efitools: fix cross-compilation on arm [Joseph Kogut]
> * Only include EFI tools if the machine feature is defined [Alex Gonzalez]
> 
> ## meta-balena-2.109.1
> ### (2023-02-06)
> 
> * resin-extra-udev-rules: Remove after all device types have been updated [Alex Gonzalez]
> 
> ## meta-balena-2.109.0
> ### (2023-02-05)
> 
> * kernel-balena: Remove apparmor support [Alex Gonzalez]
> 
> ## meta-balena-2.108.39
> ### (2023-02-03)
> 
> * flasher: handle user mode system w/out secure boot [Joseph Kogut]
> * flasher: fix keys not enrolling with secure boot enabled [Joseph Kogut]
> * flasher: fix secure boot setup with enrolled keys [Joseph Kogut]
> 
> ## meta-balena-2.108.38
> ### (2023-02-03)
> 
> 
> <details>
> <summary> Update leviathan to v2.17.4 [Kyle Harding] </summary>
> 
>> ### leviathan-2.17.4
>> #### (2023-01-28)
>> 
>> * patch: Upgrade client to v18 [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.17.3
>> #### (2023-01-26)
>> 
>> * patch: Update client dependencies [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.17.2
>> #### (2023-01-19)
>> 
>> * chore(deps): update alpine docker tag to v3.17.1 [renovate[bot]]
>> 
>> ### leviathan-2.17.1
>> #### (2023-01-19)
>> 
>> * patch: Convert balenaCloudInteractor to JS [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.17.0
>> #### (2023-01-19)
>> 
>> * chore(deps): update dependency json5 [security] [renovate[bot]]
>> 
>> ### leviathan-2.16.1
>> #### (2023-01-19)
>> 
>> * split swtpm service into separate compose file [Joseph Kogut]
>> 
>> ### leviathan-2.16.0
>> #### (2023-01-18)
>> 
>> * chore(deps): update core/contracts digest to 8392bb2 [renovate[bot]]
>> 
>> ### leviathan-2.15.1
>> #### (2023-01-17)
>> 
>> * patch: Drop config NPM package [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.15.0
>> #### (2023-01-14)
>> 
>> * chore(deps): update dependency ansi-regex [security] [renovate[bot]]
>> 
>> ### leviathan-2.14.9
>> #### (2023-01-05)
>> 
>> * compose: qemu: add swtpm service [Joseph Kogut]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.108.37
> ### (2023-02-02)
> 
> * Update balena-engine to v20.10.26 [Renovate Bot]
> 
> ## meta-balena-2.108.36
> ### (2023-02-02)
> 
> * flasher: remove duplicate EFI boot entries [Joseph Kogut]
> * flasher: create EFI boot entry [Joseph Kogut]
> * common: os-helpers-fs: fix get_dev_path_from_label w/ luks [Joseph Kogut]
> * flasher: make secure boot opt-in [Joseph Kogut]
> * flasher: ensure image is signed before enrollment [Joseph Kogut]
> * flasher: refactor secure boot block [Joseph Kogut]
> 
> ## meta-balena-2.108.35
> ### (2023-02-01)
> 
> * renovate: Add regex manager for balena-engine [Kyle Harding]
> 
> ## meta-balena-2.108.34
> ### (2023-02-01)
> 
> * docs: Add secure boot and disk encryption overview [Alex Gonzalez]
> * hostapp-update-hooks: Fail if new keys are used [Alex Gonzalez]
> * resin-init-flasher: In setupmode program new keys [Alex Gonzalez]
> 
> ## meta-balena-2.108.33
> ### (2023-02-01)
> 
> * tests: os: skip persistent logging test for pi0 [rcooke-warwick]
> 
> ## meta-balena-2.108.32
> ### (2023-02-01)
> 
> * efitools: Allow builds for ARM architecture [Alex Gonzalez]
> 
> ## meta-balena-2.108.31
> ### (2023-02-01)
> 
> * rollback-health: bind-mount EFI partition when split from boot [Michal Toman]
> 
> ## meta-balena-2.108.30
> ### (Invalid date)
> 
> * redsocks: Deploy README and sample configration file [Alexandru Costache]
> * recipes-bsp/u-boot: Import extra uboot environment from scanned devices [Alexandru Costache]
> 

</details>

# v2.108.29+rev4
## (2023-02-08)


<details>
<summary> Update contracts to 79998a238ca981b890dfb9206f50bde2d367ff7c [Renovate Bot] </summary>

> ## contracts-2.0.42
> ### (2023-02-06)
> 
> * Add golang v1.20 [Trong Nghia Nguyen]
> * Add node v19.6.0 and v18.14.0 [Trong Nghia Nguyen]
> 
> ## contracts-2.0.41
> ### (2023-02-01)
> 
> * Add support for latest dotnet releases v7 (7.0.102) and v6 (6.0.113) [Trong Nghia Nguyen]
> * Add node v19.5.0 [Trong Nghia Nguyen]
> 

</details>

# v2.108.29+rev3
## (2023-02-08)


<details>
<summary> Update balena-yocto-scripts to fe6beafdcfa7406b20257cf67a6b74cd8f59142f [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.23
> ### (2023-01-28)
> 
> * balena-generate-ami: increase import snapshot timeout [Alex Gonzalez]
> * balena-generate-ami: remove s3 temporary image if snapshot import times out [Alex Gonzalez]
> * balena-generate-ami: match instance type with image type [Alex Gonzalez]
> * balena-generate-ami: fix linter warnings [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.19.22
> ### (2023-01-25)
> 
> * balena-generate-ami: allow for staging deployments [Alex Gonzalez]
> * jenkins_generate_ami: allow for staging deployment [Alex Gonzalez]
> 

</details>

# v2.108.29+rev2
## (2023-02-08)


<details>
<summary> Update balena-yocto-scripts to a30795acce48c90b23fcac273fe0cbcc7497c779 [renovate[bot]] </summary>

> ## balena-yocto-scripts-1.19.21
> ### (2023-01-19)
> 
> * balene-generate-ami: remove key name [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.19.20
> ### (2023-01-18)
> 
> * jenkins_generate_ami: default to pull cloud-config apps from balena_os [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.19.19
> ### (2023-01-14)
> 
> * balena-generate-ami: do not remove AMI snapshot [Alex Gonzalez]
> * jenkins_generate_ami: use balena_os tokens instead of org specific token [Alex Gonzalez]
> * jenkins_build: respect the preserve build flag [Alex Gonzalez]
> * balena-generate-ami: cleanup images after deployment [Alex Gonzalez]
> * balena-generate-ami: test image before making it public [Alex Gonzalez]
> 

</details>

# v2.108.29+rev1
## (2023-02-08)


<details>
<summary> Update contracts to 8392bb27f12919d33534f01c28c8ece7c49a7975 [renovate[bot]] </summary>

> ## contracts-2.0.40
> ### (2023-01-18)
> 
> * Add golang v1.19.5 and v1.18.10 [Trong Nghia Nguyen]
> 
> ## contracts-2.0.39
> ### (2023-01-12)
> 
> * hw.device-type: Add Radxa CM3 on Raspberry Pi Compute Module 4 IO Board [Florin Sarbu]
> 

</details>

# v2.108.29
## (2023-02-07)

* layers/meta-balena: Update to v2.108.29 [Alexandru Costache]

# v2.108.19+rev2
## (2023-01-26)

* add meta-perl to bblayers.conf [Alex Gonzalez]

# v2.108.19+rev1
## (2023-01-13)

* Add ESR workflow [Alex Gonzalez]

# v2.108.19
## (2023-01-10)


<details>
<summary> Update layers/meta-balena to 707ed18ca071fb7d7d557e0774f9f479323892af [renovate[bot]] </summary>

> ## meta-balena-2.108.19
> ### (2023-01-10)
> 
> * redsocks: Increase maximum number of open files [Alex Gonzalez]
> 

</details>

# v2.108.18
## (2023-01-10)


<details>
<summary> Update layers/meta-balena to 7b8d9a8b591487aefcdcd522d385ec14abaa1be6 [renovate[bot]] </summary>

> ## meta-balena-2.108.18
> ### (2023-01-09)
> 
> * Revert "flasher: output logs to serial console" [Joseph Kogut]
> 

</details>

# v2.108.17
## (2023-01-09)


<details>
<summary> Update layers/meta-balena to 8347887ab69018c1e4bcf0a7aecbf6faf85af2bd [renovate[bot]] </summary>

> ## meta-balena-2.108.17
> ### (2023-01-09)
> 
> * Update balena-os/balena-supervisor to v14.4.10 [renovate[bot]]
> 
> ## meta-balena-2.108.16
> ### (2023-01-09)
> 
> * balena-supervisor: Set the supervisor package version [Kyle Harding]
> 

</details>

# v2.108.15+rev2
## (2023-01-09)


<details>
<summary> Update balena-yocto-scripts to 56bb055d91481023a6b6cff92d61ebfffa884139 [renovate[bot]] </summary>

> ## balena-yocto-scripts-1.19.18
> ### (2023-01-09)
> 
> * balena-generate-ami: Enable TPM support on x86_64 only [Michal Toman]
> 

</details>

* Update contracts to cbc450a40296e716e50344b3d625fb9a9b6975f6 [renovate[bot]]

# v2.108.15+rev1
## (2023-01-07)


<details>
<summary> Update contracts to d647331a48dfbc6d398139831054d41fa52f79da [renovate[bot]] </summary>

> ## contracts-2.0.37
> ### (2023-01-07)
> 
> * Add node v18.13.0 and v19.4.0 [Trong Nghia Nguyen]
> 

</details>

# v2.108.15
## (2023-01-05)


<details>
<summary> Update layers/meta-balena to b75d73b4811e1bc37546d0e2329b6acb758852da [renovate[bot]] </summary>

> ## meta-balena-2.108.15
> ### (2023-01-05)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to e23c1bb [renovate[bot]] </summary>
> 
>> ### leviathan-2.14.8
>> #### (2023-01-05)
>> 
>> * chore(deps): update dependency eslint-config-standard to 17.0.0 [renovate[bot]]
>> 
>> ### leviathan-2.14.7
>> #### (2023-01-05)
>> 
>> * worker: Deprecate the WORKER_RELEASE env var [Kyle Harding]
>> 
>> ### leviathan-2.14.6
>> #### (2023-01-05)
>> 
>> * e2e: Switch from rpi4 to rpi3 for e2e tests [Kyle Harding]
>> * core: Increase the default timeout for worker connections to 30s [Kyle Harding]
>> 
>> ### leviathan-2.14.5
>> #### (2023-01-04)
>> 
>> * renovate: Disable automerge for major and minor updates [Kyle Harding]
>> 
>> ### leviathan-2.14.4
>> #### (2023-01-04)
>> 
>> * chore(deps): update dependency typedoc to 0.23.23 [renovate[bot]]
>> 
> 
> </details>
> 
> 

</details>

# v2.108.14
## (2023-01-04)


<details>
<summary> Update layers/meta-balena to 91b8ee4980b559c90ae3330bf8ebe1c526b26728 [renovate[bot]] </summary>

> ## meta-balena-2.108.14
> ### (2023-01-04)
> 
> * tests: os: chrony: disable NTP w/ dnsmasq dbus API [Joseph Kogut]
> 

</details>

# v2.108.13
## (2023-01-04)


<details>
<summary> Update layers/meta-balena to 7aaa2abec902574d9e777a88464eda5be2810666 [renovate[bot]] </summary>

> ## meta-balena-2.108.13
> ### (2023-01-04)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 44dceb4 [renovate[bot]] </summary>
> 
>> ### leviathan-2.14.3
>> #### (2023-01-04)
>> 
>> * chore(deps): update dependency eslint to 8.31.0 [renovate[bot]]
>> 
> 
> </details>
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4383482 [renovate[bot]] </summary>
> 
>> ### leviathan-2.14.3
>> #### (2023-01-04)
>> 
>> * chore(deps): update dependency eslint to 8.31.0 [renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.108.12
> ### (2023-01-04)
> 
> * tests/hup: Avoid an old engine bug when pulling multiarch images on rpi [Kyle Harding]
> 

</details>


<details>
<summary> Update layers/meta-balena to df321d4ad4831d27188ac9bf538600ccaaabc9b3 [renovate[bot]] </summary>

> ## meta-balena-2.108.13
> ### (2023-01-04)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 44dceb4 [renovate[bot]] </summary>
> 
>> ### leviathan-2.14.3
>> #### (2023-01-04)
>> 
>> * chore(deps): update dependency eslint to 8.31.0 [renovate[bot]]
>> 
> 
> </details>
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4383482 [renovate[bot]] </summary>
> 
>> ### leviathan-2.14.3
>> #### (2023-01-04)
>> 
>> * chore(deps): update dependency eslint to 8.31.0 [renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.108.12
> ### (2023-01-04)
> 
> * tests/hup: Avoid an old engine bug when pulling multiarch images on rpi [Kyle Harding]
> 

</details>

# v2.108.10
## (2022-12-30)


<details>
<summary> Update layers/meta-balena to ef1c2dd3af72fcf8d9ac8b8df74caae0d59f4db3 [renovate[bot]] </summary>

> ## meta-balena-2.108.10
> ### (Invalid date)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 7d6326d [renovate[bot]] </summary>
> 
>> ### leviathan-2.12.3
>> #### (Invalid date)
>> 
>> * chore(deps): update dependency eslint-plugin-node to 11.1.0 [renovate[bot]]
>> 
>> ### leviathan-2.12.2
>> #### (2022-12-29)
>> 
>> * Run out-of-band e2e tests after Flowzone passes [Kyle Harding]
>> 
>> ### leviathan-2.12.1
>> #### (2022-12-29)
>> 
>> * chore(deps): update dependency eslint-plugin-jsdoc to 39.6.4 [renovate[bot]]
>> 
>> ### leviathan-2.12.0
>> #### (2022-12-29)
>> 
>> * chore(deps): update core/contracts digest to 4698e4e [renovate[bot]]
>> 
>> ### leviathan-2.11.9
>> #### (2022-12-29)
>> 
>> * chore(deps): update dependency balena-os/leviathan-worker to 2.6.13 [renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.108.9
> ### (2022-12-29)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 1dcb432 [renovate[bot]] </summary>
> 
>> ### leviathan-2.11.8
>> #### (2022-12-28)
>> 
>> * chore(deps): update dependency eslint-config-prettier to 8.5.0 [renovate[bot]]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.108.8
> ### (2022-12-28)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to e09fae4 [renovate[bot]] </summary>
> 
>> ### leviathan-2.11.7
>> #### (2022-12-28)
>> 
>> * renovate: Remove v prefix from leviathan-worker github-tags [Kyle Harding]
>> 
> 
> </details>
> 
> 
> ## meta-balena-2.108.7
> ### (2022-12-28)
> 
> * tests: os: fix modem test teardown [rcooke-warwick]
> 

</details>

# v2.108.6
## (2022-12-27)


<details>
<summary> Update layers/meta-balena to 3a45aa111217e64ef6ab8cbd16d34a12ece49a3c [renovate[bot]] </summary>

> ## meta-balena-2.108.6
> ### (2022-12-27)
> 
> * flasher: output logs to serial console [Joseph Kogut]
> 

</details>

* Update balena-yocto-scripts to 0f1d0265bbabdb2b869f6cf9363d418b52681ffc [renovate[bot]]
* Update contracts to 4698e4ef55fdc61aa3df8d8494f2cbbd306b26c9 [renovate[bot]]

# v2.108.5
## (2022-12-22)


<details>
<summary> Update layers/meta-balena to 4f5dc08a949432990996fbb0e9955d261c1282b3 [renovate[bot]] </summary>

> ## meta-balena-2.108.5
> ### (2022-12-21)
> 
> * Engine healthcheck: deal with empty uuid file [Leandro Motta Barros]
> 

</details>

# v2.108.4
## (2022-12-20)


<details>
<summary> Update layers/meta-balena to d8168e9bcdba5a017acb33a611182b9889e4c50b [renovate[bot]] </summary>

> ## meta-balena-2.108.4
> ### (2022-12-20)
> 
> * distro: For OS development, enable serial console [Alex Gonzalez]
> 

</details>

# v2.108.3+rev1
## (2022-12-20)


<details>
<summary> Update contracts to b65d5bd372587d4aaabba526d34f67c3f63ea90b [renovate[bot]] </summary>

> ## contracts-2.0.35
> ### (2022-12-20)
> 
> * hw.device-type: Add Owasys owa5X device [Alvaro Guzman]
> 

</details>

# v2.108.3
## (2022-12-20)


<details>
<summary> Update layers/meta-balena to 29f12b0d5adc6cdfa993f68e00422371708342d9 [renovate[bot]] </summary>

> ## meta-balena-2.108.3
> ### (2022-12-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to f06d285 [renovate[bot]] </summary>
> 
>> ### leviathan-2.11.6
>> #### (2022-12-16)
>> 
>> * Fix renovate extends syntax to include balena-io config [Kyle Harding]
>> 
>> ### leviathan-2.11.5
>> #### (2022-12-16)
>> 
>> * renovate: Inherit settings from balena-io/renovate-config [Kyle Harding]
>> 
>> ### leviathan-2.11.4
>> #### (2022-12-16)
>> 
>> * add logging and timeout to balena push [rcooke-warwick]
>> 
> 
> </details>
> 
> 

</details>

# v2.108.2
## (2022-12-19)


<details>
<summary> Update layers/meta-balena to 749dd795aa3d3c79eee071a5c8c4fd2a305af08e [renovate[bot]] </summary>

> ## meta-balena-2.108.2
> ### (2022-12-19)
> 
> * Update balena-os/balena-supervisor to v14.4.9 [renovate[bot]]
> 

</details>

# v2.108.1
## (2022-12-18)


<details>
<summary> Update layers/meta-balena to 1d8c6eeed258f1205d6b1e0b78088ea867308b80 [renovate[bot]] </summary>

> ## meta-balena-2.108.1
> ### (2022-12-18)
> 
> * common: signing: improve debug output on failure [Joseph Kogut]
> 

</details>

# v2.108.0
## (2022-12-17)


<details>
<summary> Update layers/meta-balena to 1b3b0a273b8aeb2ac69805253657c7ec2ec670b4 [renovate[bot]] </summary>

> ## meta-balena-2.108.0
> ### (2022-12-16)
> 
> * Update NetworkManager to 1.40.4 [Zahari Petkov]
> 

</details>

# v2.107.40
## (2022-12-16)


<details>
<summary> Update layers/meta-balena to 6e039cdc2a8f60d117853db48327c166a0826518 [renovate[bot]] </summary>

> ## meta-balena-2.107.40
> ### (2022-12-16)
> 
> * Add upstream resolvconf 1.91 recipe for kirkstone [Zahari Petkov]
> 
> ## meta-balena-2.107.39
> ### (2022-12-16)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to f44bbbd [renovate[bot]] </summary>
> 
>> ### leviathan-2.11.3
>> #### (2022-12-16)
>> 
>> * Disable renovate config for now [Kyle Harding]
>> * Restore worker release env var [Kyle Harding]
>> 
>> ### leviathan-2.11.2
>> #### (2022-12-15)
>> 
>> * Update Node.js to v12.22.12 [Renovate Bot]
>> 
>> ### leviathan-2.11.1
>> #### (2022-12-15)
>> 
>> * Remove dependabot as renovate is enabled in balena-io/renovate-config [Kyle Harding]
>> * Pin worker to a release and add renovate regex template [Kyle Harding]
>> 
>> ### leviathan-2.11.0
>> #### (2022-12-15)
>> 
>> * Update core/contracts digest to 08f029b [Renovate Bot]
>> 
>> ### leviathan-2.10.12
>> #### (2022-12-15)
>> 
>> * Revert "Avoid conflicting docker subnets" [Vipul Gupta]
>> 
> 
> </details>
> 
> 

</details>

# v2.107.38+rev2
## (2022-12-16)


<details>
<summary> Update contracts to b6bdc537c9f9d224301152a0291682172320bf6a [renovate[bot]] </summary>

> ## contracts-2.0.34
> ### (2022-12-16)
> 
> * Flowzone: Allow external contributions [Florin Sarbu]
> 
> ## contracts-2.0.33
> ### (2022-12-16)
> 
> * Flowzone: Use inherited secrets [Florin Sarbu]
> 

</details>

# v2.107.38+rev1
## (2022-12-16)


<details>
<summary> Update balena-yocto-scripts to 67cb61f9209482ddd22b3f98ebf6cb3609f0acb7 [renovate[bot]] </summary>

> ## balena-yocto-scripts-1.19.16
> ### (2022-12-16)
> 
> * dockerfile: balena-push-env: update balena CLI version to v14.5.15 [Alex Gonzalez]
> * jenkins_generate_ami: add balena org for preloaded app [Alex Gonzalez]
> * jenkins_generate_ami: distinguish between staging and production [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.19.15
> ### (2022-12-16)
> 
> * workflows: add flowzone [Alex Gonzalez]
> 

</details>

# v2.107.38
## (2022-12-16)


<details>
<summary> Update layers/meta-balena to fb94465957a60691b15731b39b6b22ad616a62d4 [renovate[bot]] </summary>

> ## meta-balena-2.107.38
> ### (2022-12-16)
> 
> * Update balena-os/balena-supervisor to v14.4.8 [renovate[bot]]
> 

</details>

# v2.107.37
## (2022-12-15)


<details>
<summary> Update layers/meta-balena to 66694d0ba5536dfde9087c2aebc6785730414328 [renovate[bot]] </summary>

> ## meta-balena-2.107.37
> ### (2022-12-15)
> 
> * tests: cloud: simplify apps to speedup suite [rcooke-warwick]
> 

</details>

# v2.107.36+rev1
## (2022-12-15)


<details>
<summary> Update contracts to 08f029b5c82e71b9b25fbeef4805815bfa4c24aa [renovate[bot]] </summary>

> ## contracts-2.0.32
> ### (2022-12-15)
> 
> * Add node v19.3.0 v16.19.0 and v14.21.2 [Trong Nghia Nguyen]
> 

</details>

# v2.107.36
## (2022-12-15)


<details>
<summary> Update layers/meta-balena to fad0927777fe491bb531261b1ea53e1fdd4a00a1 [renovate[bot]] </summary>

> ## meta-balena-2.107.36
> ### (2022-12-15)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 48ffd13 [renovate[bot]] </summary>
> 
>> ### leviathan-2.10.11
>> #### (2022-12-14)
>> 
>> * Avoid conflicting docker networks [Kyle Harding]
>> 
> 
> </details>
> 
> 

</details>

# v2.107.35
## (2022-12-15)


<details>
<summary> Update layers/meta-balena to 6bba8a6b779d93ad1765708ca6704db90ec81769 [renovate[bot]] </summary>

> ## meta-balena-2.107.35
> ### (2022-12-15)
> 
> * patch: Add default debug object to test config [Vipul Gupta (@vipulgupta2048)]
> 

</details>

# v2.107.34
## (2022-12-14)


<details>
<summary> Update layers/meta-balena to 47c8a998af71d0285ba0029aea1aa145fdc2a4b4 [renovate[bot]] </summary>

> ## meta-balena-2.107.34
> ### (2022-12-14)
> 
> * initrdscripts: Wait for udev processing to complete when unlocking LUKS devices [Michal Toman]
> 

</details>

# v2.107.33
## (2022-12-14)


<details>
<summary> Update layers/meta-balena to 9811fd442944eca14af2c590bb4dde64949f09b7 [renovate[bot]] </summary>

> ## meta-balena-2.107.33
> ### (2022-12-14)
> 
> * tests: hup: clean up inactive partition pre hup [rcooke-warwick]
> 

</details>

# v2.107.32
## (2022-12-14)


<details>
<summary> Update layers/meta-balena to 6dd2fc68bc13b2d8ad4527a1623da292828ed1c9 [renovate[bot]] </summary>

> ## meta-balena-2.107.32
> ### (2022-12-14)
> 
> * tests/cloud: Increase the wait time for services to start [Kyle Harding]
> 

</details>

# v2.107.31
## (2022-12-14)


<details>
<summary> Update layers/meta-balena to f342a122039f97e06319ba497b5f6342e1597656 [renovate[bot]] </summary>

> ## meta-balena-2.107.31
> ### (2022-12-14)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 27b78a4 [renovate[bot]] </summary>
> 
>> ### leviathan-2.10.10
>> #### (2022-12-13)
>> 
>> * Enable external contributions via flowzone [Kyle Harding]
>> 
> 
> </details>
> 
> 

</details>

# v2.107.30
## (2022-12-13)


<details>
<summary> Update layers/meta-balena to 654c0b9b5b019196e10b348471a50bc7e2e614a8 [renovate[bot]] </summary>

> ## meta-balena-2.107.30
> ### (2022-12-13)
> 
> * extra-udev-rules: Update teensy.rules [Alex Gonzalez]
> * extra-udev-rules: Rename recipe [Alex Gonzalez]
> 

</details>

# v2.107.29
## (2022-12-13)


<details>
<summary> Update layers/meta-balena to 79367a045b9e8d483e3d330b70d43cadc5462f78 [renovate[bot]] </summary>

> ## meta-balena-2.107.29
> ### (2022-12-13)
> 
> * balena-image-initramfs: disable redundant compression [Joseph Kogut]
> 

</details>

# v2.107.28
## (2022-12-12)


<details>
<summary> Update layers/meta-balena to 0359cad249077b459a6dbc7bb9ba026fcae91a15 [renovate[bot]] </summary>

> ## meta-balena-2.107.28
> ### (2022-12-12)
> 
> * initrdscripts: Only unlock LUKS partitions on the OS drive [Michal Toman]
> 

</details>

# v2.107.27
## (2022-12-12)


<details>
<summary> Update layers/meta-balena to 2ad93348592235ec26760b9f4e3f8b21f0d1d03f [renovate[bot]] </summary>

> ## meta-balena-2.107.27
> ### (2022-12-12)
> 
> * chrony: disable reverse dns lookups in healthcheck [Ken Bannister]
> 

</details>


<details>
<summary> Update layers/meta-balena to d5e33e207a60caaf8fe6b83326cad8b6e94a47e5 [renovate[bot]] </summary>

> ## meta-balena-2.107.27
> ### (2022-12-12)
> 
> * chrony: disable reverse dns lookups in healthcheck [Ken Bannister]
> 

</details>

# v2.107.23+rev1
## (2022-12-10)


<details>
<summary> Update contracts to 0357433005e9ea7ace7876530d910eeb8386c980 [renovate[bot]] </summary>

> ## contracts-2.0.31
> ### (2022-12-10)
> 
> * Add partials for dotnet v7 [Trong Nghia Nguyen]
> 
> ## contracts-2.0.30
> ### (2022-12-09)
> 
> * Add support for Alpine Linux v3.17 [Trong Nghia Nguyen]
> * Add dotnet v7, update v6.x and v3.x to latest versions [Trong Nghia Nguyen]
> * Add Python v3.11.1 v3.10.9 v3.9.16 v3.8.16 and v3.7.16 [Trong Nghia Nguyen]
> * Add Golang v1.19.4 and v1.18.9 [Trong Nghia Nguyen]
> 

</details>

# v2.107.23
## (2022-12-09)


<details>
<summary> Update layers/meta-balena to 581e322552bf300bc136f2bc553558d020cc313c [renovate[bot]] </summary>

> ## meta-balena-2.107.23
> ### (2022-12-09)
> 
> * patch: Add product documentation [Vipul Gupta (@vipulgupta2048)]
> 

</details>

# v2.107.22
## (2022-12-09)


<details>
<summary> Update layers/meta-balena to 0b95d62f50f71a7aea94e383812cb8fcd0927b0b [renovate[bot]] </summary>

> ## meta-balena-2.107.22
> ### (2022-12-09)
> 
> * tests: os: fsck: make compatible with old yocto releaes [rcooke-warwick]
> 

</details>

# v2.107.21
## (2022-12-08)


<details>
<summary> Update layers/meta-balena to be29271a011eec9121d17db5be03824ff78163cd [renovate[bot]] </summary>

> ## meta-balena-2.107.21
> ### (2022-12-08)
> 
> * tests/connectivity: Run the proxy tests with the actual redsocks uid of the DUT [Florin Sarbu]
> 

</details>

# v2.107.20
## (2022-12-08)


<details>
<summary> Update layers/meta-balena to 867c3a93cf533c63fc57703d08f3b3d2af554746 [renovate[bot]] </summary>

> ## meta-balena-2.107.20
> ### (2022-12-07)
> 
> * kernel-balena: enable zstd compression [Joseph Kogut]
> 

</details>

# v2.107.19
## (2022-12-06)


<details>
<summary> Update layers/meta-balena to a2287559a0625ca82d362981105353eddcb627ec [renovate[bot]] </summary>

> ## meta-balena-2.107.19
> ### (2022-12-06)
> 
> * image_types_balena: generate bmap file [Joseph Kogut]
> * flasher: write disk image skipping sparse blocks [Joseph Kogut]
> * image_types_balena: create sparse disk image [Joseph Kogut]
> 

</details>

# v2.107.18
## (2022-12-04)


<details>
<summary> Update layers/meta-balena to 1ca7d4bad4a759051bb8f30a284ed24070260790 [renovate[bot]] </summary>

> ## meta-balena-2.107.18
> ### (2022-12-04)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to fe4d6a1 [renovate[bot]] </summary>
> 
>> ### leviathan-2.10.9
>> #### (2022-12-02)
>> 
>> * Revert "docker-compose: stop using the default docker bridge" [Kyle Harding]
>> 
> </details>
> 
> 
</details>

# v2.107.17
## (2022-12-02)


<details>
<summary> Update layers/meta-balena to 3da13b6ca6f9c2ae43ede8391f3e48891ca70528 [renovate[bot]] </summary>

> ## meta-balena-2.107.17
> ### (2022-12-02)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to de97fa2 [renovate[bot]] </summary>
> 
>> ### leviathan-2.10.8
>> #### (Invalid date)
>> 
>> * patch: Improve archivelogs journalctl command [Vipul Gupta (@vipulgupta2048)]
>> * core: Reduce to 30 the retries number when trying to get the IP address of the DUT [Florin Sarbu]
>> 
>> ### leviathan-2.10.7
>> #### (Invalid date)
>> 
>> * docker-compose: stop using the default docker bridge [Alex Gonzalez]
>> 
>> ### leviathan-2.10.6
>> #### (2022-11-29)
>> 
>> * os/balenaos: Remove hidden attribute from DUT wireless connection file [Alexandru Costache]
>> 
>> ### leviathan-2.10.5
>> #### (2022-11-29)
>> 
>> * patch: Add debug: unstable to docs [Vipul Gupta (@vipulgupta2048)]
>> 
> </details>
> 
> 
</details>

# v2.107.16
## (2022-12-02)


<details>
<summary> Update layers/meta-balena to 4b2fb9d832801f84f90147ec2a5b3fba56cd194e [renovate[bot]] </summary>

> ## meta-balena-2.107.16
> ### (2022-12-01)
> 
> * Refactor and clean up the purge data tests [Kyle Harding]
> 
</details>

# v2.107.15
## (2022-12-01)


<details>
<summary> Update layers/meta-balena to 57b65123e0804b4447c6808db5780dd26cd31dc0 [renovate[bot]] </summary>

> ## meta-balena-2.107.15
> ### (2022-12-01)
> 
> * Updated CBS Docs Updated link to the CDS Product Repo [Ryan H]
> 
</details>

# v2.107.14
## (2022-11-30)


<details>
<summary> Update layers/meta-balena to 8ea20f929eeb3f52b23874c3bd951c961329ad29 [renovate[bot]] </summary>

> ## meta-balena-2.107.14
> ### (Invalid date)
> 
> * test: os: fix search for active interface [rcooke-warwick]
> 
</details>

# v2.107.13+rev1
## (2022-11-30)


<details>
<summary> Update contracts to 5d83fa7ad3a0c95db49ee465c9a77845611f3a3b [renovate[bot]] </summary>

> ## contracts-2.0.29
> ### (Invalid date)
> 
> * Add node v19.2.0 [Trong Nghia Nguyen]
> 
</details>

# v2.107.13
## (2022-11-29)


<details>
<summary> Update layers/meta-balena to e3888e2b46676499f47c148431d9d457535c6871 [renovate[bot]] </summary>

> ## meta-balena-2.107.13
> ### (2022-11-29)
> 
> * balena-image-flasher: Include LUKS variant of GRUB config with FDE in place [Michal Toman]
> 
</details>

# v2.107.12
## (2022-11-28)


<details>
<summary> Update layers/meta-balena to 3e67facb7e983b198f29a67ae70a3ff5d9e7a90c [renovate[bot]] </summary>

> ## meta-balena-2.107.12
> ### (2022-11-28)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 61016ad [renovate[bot]] </summary>
> 
>> ### leviathan-2.10.4
>> #### (2022-11-25)
>> 
>> * bump contracts to 2.0.27 [rcooke-warwick]
>> 
>> ### leviathan-2.10.3
>> #### (2022-11-24)
>> 
>> * On Apple Silicon we should install balena CLI via npm [Kyle Harding]
>> 
> </details>
> 
> 
</details>

# v2.107.11
## (2022-11-26)


<details>
<summary> Update layers/meta-balena to a539a5fb1d5c036bf513e52e243634722344d4c7 [renovate[bot]] </summary>

> ## meta-balena-2.107.11
> ### (2022-11-25)
> 
> * add os testing docs [rcooke-warwick]
> 
</details>

# v2.107.10
## (2022-11-25)


<details>
<summary> Update layers/meta-balena to fbf651fead37336e826d709f48255897962bdbd5 [renovate[bot]] </summary>

> ## meta-balena-2.107.10
> ### (2022-11-25)
> 
> * balena-image.bb: Include bits for LUKS when FDE is enabled [Michal Toman]
> 
> ## meta-balena-2.107.9
> ### (2022-11-24)
> 
> * resin-init-flasher: Fix double /dev/ prefix when encrypting partitions [Michal Toman]
> * grub-conf: fix partition indexes in LUKS config [Michal Toman]
> * os-helpers-fs: add dependency on parted [Michal Toman]
> * hostapp-update-hooks: use stage2 bootloader GRUB config when using LUKS [Michal Toman]
> * balena-rollback: Fix partition index detection for luks devices [Michal Toman]
> * balena-rollback: Find following symbolic links [Alex Gonzalez]
> * hostapp-update-hooks: Find following symlinks [Alex Gonzalez]
> * hostapp-update-hooks: Fix partition index detection for luks devices [Alex Gonzalez]
> 
</details>

# v2.107.8
## (2022-11-24)


<details>
<summary> Update layers/meta-balena to ce3b3d7d17723fd03a4df278c6baff10b29be22e [renovate[bot]] </summary>

> ## meta-balena-2.107.8
> ### (2022-11-24)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to bdf8eb2 [renovate[bot]] </summary>
> 
>> ### leviathan-2.10.2
>> #### (2022-11-23)
>> 
>> * add high level architecture overview [rcooke-warwick]
>> 
>> ### leviathan-2.10.1
>> #### (2022-11-23)
>> 
>> * Add conditions for Apple Silicon workstations [Kyle Harding]
>> 
> </details>
> 
> 
</details>

# v2.107.7
## (2022-11-23)


<details>
<summary> Update layers/meta-balena to 417b9c6fc8fb6423c9ed71cd7cc098b0b8e97f2b [renovate[bot]] </summary>

> ## meta-balena-2.107.7
> ### (2022-11-23)
> 
> * tests: ssh-auth: rework local authentication with cloud keys to work in testbots [Alex Gonzalez]
> * ssh-auth: do not use a separate custom key [Alex Gonzalez]
> * Revert "test: ssh-auth: fix test cases using custom keys" [Alex Gonzalez]
> 
</details>

# v2.107.6
## (2022-11-23)


<details>
<summary> Update layers/meta-balena to 1add3a4b003475a96b0414a5dec83152eab58bf3 [renovate[bot]] </summary>

> ## meta-balena-2.107.6
> ### (2022-11-22)
> 
> * Update balena-os/balena-supervisor to v14.4.4 [renovate[bot]]
> 
</details>

# v2.107.5
## (2022-11-22)


<details>
<summary> Update layers/meta-balena to d91e674a5bffd7f35944265d244b360bf6e3e8b9 [renovate[bot]] </summary>

> ## meta-balena-2.107.5
> ### (2022-11-22)
> 
> * Update balena-os/balena-supervisor to v14.4.2 [renovate[bot]]
> 
</details>

# v2.107.4+rev1
## (2022-11-21)

* conf/layer: Enable firmware compression [Alexandru Costache]
* conf/layer: unmask connectivity packagegroup [Alexandru Costache]

# v2.107.4
## (2022-11-20)


<details>
<summary> Update layers/meta-balena to 62205779cf90d2ea1c05e95c0a27074822e6e10f [renovate[bot]] </summary>

> ## meta-balena-2.107.4
> ### (2022-11-19)
> 
> * Update balena-os/balena-supervisor to v14.4.1 [renovate[bot]]
> 
</details>

# v2.107.3
## (2022-11-19)


<details>
<summary> Update layers/meta-balena to 8aed005616dd0baa4605440cca234be049354070 [renovate[bot]] </summary>

> ## meta-balena-2.107.3
> ### (2022-11-19)
> 
> * kernel-balena: Kernel version check should include provided version [Alex Gonzalez]
> 
</details>

# v2.107.2
## (2022-11-18)


<details>
<summary> Update layers/meta-balena to a2d882935a9f80b1b685784d7f83d9d81c9805ee [renovate[bot]] </summary>

> ## meta-balena-2.107.2
> ### (2022-11-18)
> 
> * chronyd: allow service status notification socket access to all [Alex Gonzalez]
> * chrony: update to version 4.2 [Alex Gonzalez]
> 
</details>

# v2.107.1
## (2022-11-18)


<details>
<summary> Update layers/meta-balena to df352d2fcc6c70f7eb00e5276208510fe7ec9822 [renovate[bot]] </summary>

> ## meta-balena-2.107.1
> ### (2022-11-17)
> 
> * docs: add RAID setup info [Joseph Kogut]
> 
</details>

# v2.107.0
## (2022-11-17)


<details>
<summary> Update layers/meta-balena to 7dd85ab83df0e2987cfecf4ea0cfcb9d96a020fc [renovate[bot]] </summary>

> ## meta-balena-2.107.0
> ### (2022-11-17)
> 
> * Update balena-os/balena-supervisor to v14.4.0 [renovate[bot]]
> 
</details>

# v2.106.8
## (2022-11-17)


<details>
<summary> Update layers/meta-balena to 8c48d6b05236f1ab2fe8b081181947ed8683b0f1 [renovate[bot]] </summary>

> ## meta-balena-2.106.8
> ### (2022-11-17)
> 
> * classes: kernel-balena: add wireguard module [Alex Gonzalez]
> 
</details>

# v2.106.7
## (2022-11-15)


<details>
<summary> Update layers/meta-balena to f64f63370e54d5ed14e124578ed9193c765ade92 [renovate[bot]] </summary>

> ## meta-balena-2.106.7
> ### (2022-11-15)
> 
> * test: ssh-auth: fix test cases using custom keys [Alex Gonzalez]
> 
</details>

# v2.106.6
## (2022-11-15)


<details>
<summary> Update layers/meta-balena to 0bcd2db1e6e5bf04ad2882028aa26cbab0ee49ea [renovate[bot]] </summary>

> ## meta-balena-2.106.6
> ### (2022-11-15)
> 
> * Update balena-os/balena-supervisor to v14.3.3 [renovate[bot]]
> 
</details>

# v2.106.5+rev1
## (2022-11-14)


<details>
<summary> Update balena-yocto-scripts to 3fbd0884bd7d599664587d0ab25fea22d77323ba [renovate[bot]] </summary>

> ## balena-yocto-scripts-1.19.14
> ### (2022-11-10)
> 
> * jenkins_generate_ami: use a different token [Alex Gonzalez]
> 
</details>

# v2.106.5
## (2022-11-14)


<details>
<summary> Update layers/meta-balena to af180bb6f4c61940cbf23d0b92dbceadea10aa3f [renovate[bot]] </summary>

> ## meta-balena-2.106.5
> ### (2022-11-14)
> 
> * openvpn: fix a race condition that leaves system with no running supervisor [Alex Gonzalez]
> 
</details>

# v2.106.4
## (2022-11-12)


<details>
<summary> Update layers/meta-balena to 5f789c7e57c7be71b8e333ac7127a809d2161935 [renovate[bot]] </summary>

> ## meta-balena-2.106.4
> ### (2022-11-12)
> 
> * ssh-auth: setConfig: run synchronously [Alex Gonzalez]
> * cloud: ssh-auth: use custom path for custom key [Alex Gonzalez]
> * balena-config-vars: Set permissions for cache file [Alex Gonzalez]
> 
> ## meta-balena-2.106.3
> ### (2022-11-11)
> 
> * common: kernel-devsrc: fix pseudo abort [Joseph Kogut]
> 
</details>

# v2.106.2
## (2022-11-11)


<details>
<summary> Update layers/meta-balena to 301f76a3232fb25463f89f6382eb0e14189dcc0e [renovate[bot]] </summary>

> ## meta-balena-2.106.2
> ### (2022-11-10)
> 
> * flasher: minor formatting [Joseph Kogut]
> * flasher: fix detection and exclusion of installation media [Joseph Kogut]
> * flasher: properly expand device_pattern globs [Joseph Kogut]
> 
> ## meta-balena-2.106.1
> ### (2022-11-10)
> 
> * tests: cloud: use cloud ssh to avoid race cond [rcooke-warwick]
> 
</details>

# v2.106.0
## (2022-11-10)


<details>
<summary> Update layers/meta-balena to c5f580c7bd8e7d1391331c1611ab340be68d8d6a [renovate[bot]] </summary>

> ## meta-balena-2.106.0
> ### (2022-11-10)
> 
> * Update balena-os/balena-supervisor to v14.3.0 [renovate[bot]]
> 
</details>

# v2.105.32
## (2022-11-09)


<details>
<summary> Update layers/meta-balena to b6e5de2abcadd369a37891b17494048d6a82b1cc [renovate[bot]] </summary>

> ## meta-balena-2.105.32
> ### (2022-11-09)
> 
> * Enable network access for tasks talking to the signing service [Michal Toman]
> 
</details>

# v2.105.31+rev1
## (2022-11-09)


<details>
<summary> Update contracts to b20827d63cbe7b1168f2b63b3bde216231e1b4ba [renovate[bot]] </summary>

> ## contracts-2.0.28
> ### (2022-11-09)
> 
> * Add node v18.12.1 [Trong Nghia Nguyen]
> 
</details>

# v2.105.31
## (2022-11-08)


<details>
<summary> Update layers/meta-balena to 072a02ba1b9b2f5cb4f1a520c7d321e17dca1eb5 [renovate[bot]] </summary>

> ## meta-balena-2.105.31
> ### (2022-11-08)
> 
> * Add meta-balena-esr workflow [Alex Gonzalez]
> 
</details>

# v2.105.30
## (2022-11-08)


<details>
<summary> Update layers/meta-balena to 0d399dcb9ac7ece013f76a119e8643228eb114b7 [renovate[bot]] </summary>

> ## meta-balena-2.105.30
> ### (2022-11-08)
> 
> * tests: os: ensure by-state links are created [Joseph Kogut]
> 
</details>

# v2.105.29
## (2022-11-07)


<details>
<summary> Update layers/meta-balena to ba7bbfb01a96a2dea3d02f01ea37f8bb4b3cb0d8 [renovate[bot]] </summary>

> ## meta-balena-2.105.29
> ### (2022-11-07)
> 
> * prepare-openvpn: do not use cached configuration [Alex Gonzalez]
> 
</details>

# v2.105.28+rev1
## (2022-11-07)


<details>
<summary> Update contracts to 29ecc3f3077027524ea9540cbaa81a12b265d42c [renovate[bot]] </summary>

> ## contracts-2.0.27
> ### (2022-11-07)
> 
> * Add go v1.19.3 and v1.18.8 [Trong Nghia Nguyen]
> * Add node v19.0.1 v16.18.1 and v14.21.1 [Trong Nghia Nguyen]
> 
</details>

# v2.105.28
## (2022-11-06)


<details>
<summary> Update layers/meta-balena to 496bde37adf3bdabcf3baa3c3dbbaba8ed2c59e1 [renovate[bot]] </summary>

> ## meta-balena-2.105.28
> ### (2022-11-06)
> 
> * patch: Delete conf.js for test suites [Vipul Gupta (@vipulgupta2048)]
> 
</details>

# v2.105.27
## (2022-11-04)


<details>
<summary> Update layers/meta-balena to 4f26a52c25bd3b246cc623b271873891da2fd737 [renovate[bot]] </summary>

> ## meta-balena-2.105.27
> ### (2022-11-04)
> 
> * wpa-supplicant: Sync with v2.10 from upstream [Zahari Petkov]
> 
</details>

# v2.105.26
## (2022-11-04)


<details>
<summary> Update layers/meta-balena to 397943469235f9eb67a55ce5c98e01e8afbc641e [renovate[bot]] </summary>

> ## meta-balena-2.105.26
> ### (2022-11-04)
> 
> * patch: Skip HUP suite if no releases found [Vipul Gupta (@vipulgupta2048)]
> 
</details>

# v2.105.25
## (2022-11-04)


<details>
<summary> Update layers/meta-balena to 81cdced65f90570af857c9cf012775558003c1c5 [renovate[bot]] </summary>

> ## meta-balena-2.105.25
> ### (2022-11-04)
> 
> * Update balena-os/balena-supervisor to v14.2.20 [renovate[bot]]
> 
</details>

# v2.105.24
## (2022-11-03)


<details>
<summary> Update layers/meta-balena to 912634a99a4ae09855c2c517c620ec16f843dd95 [renovate[bot]] </summary>

> ## meta-balena-2.105.24
> ### (2022-11-03)
> 
> * Update balena-os/balena-supervisor to v14.2.18 [renovate[bot]]
> 
</details>

# v2.105.23
## (2022-11-01)


<details>
<summary> Update layers/meta-balena to a2b5edbaf873fce9fb0dbe6564aaa590af9849dc [renovate[bot]] </summary>

> ## meta-balena-2.105.23
> ### (2022-11-01)
> 
> * tests: hup: handle exception when unwrapping non-flasher image [Joseph Kogut]
> 
</details>

# v2.105.22
## (2022-10-31)


<details>
<summary> Update layers/meta-balena to 24deb5194be2c96b14f8bd4343555bf855f6ca06 [renovate[bot]] </summary>

> ## meta-balena-2.105.22
> ### (2022-11-01)
> 
> * Update Docs Link Updated the link in the docs to the device-type listings (on hub as SOT) [Ryan H]
> 
</details>

# v2.105.21+rev3
## (2022-10-31)


<details>
<summary> Update contracts to edff7336f8c7fd074aed1fd087a595ee2ca05651 [renovate[bot]] </summary>

> ## contracts-2.0.26
> ### (2022-11-01)
> 
> * Add Python v3.11.0 v3.10.8 v3.9.15 v3.8.15 and v3.7.15 [Trong Nghia Nguyen]
> 
</details>

# v2.105.21+rev2
## (2022-10-28)


<details>
<summary> Update contracts to 3690dee624859ed23f2ee9afaa112638cda5cee3 [renovate[bot]] </summary>

> ## contracts-2.0.25
> ### (2022-10-27)
> 
> * Fix incorrect partials in device type contracts [Micah Halter]
> 
> ## contracts-2.0.24
> ### (2022-10-27)
> 
> * Add node v18.12.0 [Trong Nghia Nguyen]
> 
</details>

# v2.105.21+rev1
## (2022-10-27)

* Add changelog header [Alex Gonzalez]

# v2.71.4+rev1
## (2021-03-02)

# v2.105.21
## (2022-10-27)


<details>
<summary> Update layers/meta-balena to 2e9f69012d326b5925304c9d25427c5cc46dfbd4 [renovate[bot]] </summary>

> ## meta-balena-2.105.21
> ### (2022-10-27)
> 
> * openssh: allow RSA signatures with SHA1 algorithms [Alex Gonzalez]
> 
</details>

# v2.105.20
## (2022-10-26)


<details>
<summary> Update layers/meta-balena to 6fe97ecc67ba4dc83fb5ff21d801e9062d4179d4 [renovate[bot]] </summary>

> ## meta-balena-2.105.20
> ### (2022-10-26)
> 
> * meta-resin-sumo: libical: Fix build QA error [Alex Gonzalez]
> 
> ## meta-balena-2.105.19
> ### (2022-10-26)
> 
> * meta-resin-sumo: keep tpm2-tools in 5.0 [Alex Gonzalez]
> 
</details>

# v2.105.18
## (2022-10-26)


<details>
<summary> Update layers/meta-balena to ad75f015f985b1dff097568475d80c05924bfdae [renovate[bot]] </summary>

> ## meta-balena-2.105.18
> ### (2022-10-25)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to f83df7d [renovate[bot]] </summary>
> 
>> ### leviathan-2.10.0
>> #### (2022-10-25)
>> 
>> * minor: Add @balena/leviathan-test-helpers package [Vipul Gupta (@vipulgupta2048)]
>> 
> </details>
> 
> 
</details>

# v2.105.17+rev1
## (2022-10-25)


<details>
<summary> Update contracts to c311e6f8a9832587b3bb687b22a92574b790c688 [renovate[bot]] </summary>

> ## contracts-2.0.23
> ### (2022-10-25)
> 
> * sw.os+hw.device-type: Add distro-config.tpl for jetson-agx-orin-devkit [Alexandru Costache]
> 
</details>

# v2.105.17
## (2022-10-24)


<details>
<summary> Update layers/meta-balena to 5c78a62b8409752294e244bd1ecc111b4b969da7 [renovate[bot]] </summary>

> ## meta-balena-2.105.17
> ### (2022-10-21)
> 
> * tests: hup: reduce num. flashes and  hostapp sends [rcooke-warwick]
> 
</details>

# v2.105.16+rev3
## (2022-10-24)


<details>
<summary> Update contracts to 67fb73772ae7ecfb93109e9e42e8b33465a61ec0 [renovate[bot]] </summary>

> ## contracts-2.0.22
> ### (2022-10-24)
> 
> * hw+device-type: Add jetson-agx-orin-devkit device type [Alexandru Costache]
> 
</details>

# v2.105.16+rev2
## (2022-10-21)


<details>
<summary> Update balena-yocto-scripts to 7c5b9c44fbd4039c3387c8b74e8efae8fa9f37d6 [renovate[bot]] </summary>

> ## balena-yocto-scripts-1.19.13
> ### (2022-10-21)
> 
> * jenkins_build: Only deploy AMI after deploying a final release [Alex Gonzalez]
> 
</details>

# v2.105.16+rev1
## (2022-10-20)


<details>
<summary> Update contracts to 38de093f2a5afdb1948b295ba11a18b6ebe626e9 [renovate[bot]] </summary>

> ## contracts-2.0.21
> ### (2022-10-20)
> 
> * Add node v19.0.0 [Trong Nghia Nguyen]
> 
</details>

# v2.105.16
## (2022-10-20)


<details>
<summary> Update layers/meta-balena to 0c378990ffead64c9141e82f76299914c416436d [renovate[bot]] </summary>

> ## meta-balena-2.105.16
> ### (2022-10-20)
> 
> * common: openvpn: remove resin.conf [Joseph Kogut]
> 
</details>

# v2.105.15
## (2022-10-19)


<details>
<summary> Update layers/meta-balena to ec41853b477877d096d2eff72db59668f58b684b [renovate[bot]] </summary>

> ## meta-balena-2.105.15
> ### (2022-10-19)
> 
> * Revert "chrony: update to version 4.1 to match kirkstone's version" [Alex Gonzalez]
> 
</details>

# v2.105.14
## (2022-10-18)


<details>
<summary> Update layers/meta-balena to 85705947f289798d36c534aae5dc3582627e2a99 [renovate[bot]] </summary>

> ## meta-balena-2.105.14
> ### (2022-10-18)
> 
> * patch: Enable RPi3-64 for Device tree tests [Vipul Gupta (@vipulgupta2048)]
> 
</details>

# v2.105.13
## (2022-10-18)


<details>
<summary> Update layers/meta-balena to b33d3aa9a17eabe4f88f6086fce008862ad43ba1 [renovate[bot]] </summary>

> ## meta-balena-2.105.13
> ### (2022-10-18)
> 
> * ntp: Remove race condition from directory creation [Alex Gonzalez]
> 
</details>

# v2.105.12
## (2022-10-17)


<details>
<summary> Update layers/meta-balena to bfb53e361ce9a3205e9c468f7c83b614acb3c52e [renovate[bot]] </summary>

> ## meta-balena-2.105.12
> ### (2022-10-17)
> 
> * classes: kernel-balena: Allow aufs patching to use network [Alex Gonzalez]
> 
> ## meta-balena-2.105.11
> ### (2022-10-13)
> 
> * Update balena-os/balena-supervisor to v14.2.10 [renovate[bot]]
> 
</details>

# v2.105.10+rev2
## (2022-10-15)


<details>
<summary> Update contracts to f9e017074a7d7e26f5b56642fa86d2533f349f33 [renovate[bot]] </summary>

> ## contracts-2.0.20
> ### (2022-10-14)
> 
> * Add Golang v1.19.2 and v1.18.7 [Trong Nghia Nguyen]
> * Add node v18.11.0 and v16.18.0 [Trong Nghia Nguyen]
> 
</details>

# v2.105.10+rev1
## (2022-10-14)

* Switch from balenaCI to flowzone [Alex Gonzalez]

# v2.105.10
## (2022-10-13)


<details>
<summary> Update contracts to 6f3ccc3060c64de164d6fd60a0bc65b2d8ceb5d3 [renovate[bot]] </summary>

> ## contracts-2.0.19
> ### (2022-10-05)
> 
> * Update dotnet 6.0 and 3.1 to latest version [Trong Nghia Nguyen]
> * Add Python v3.10.7 v3.9.14 v3.8.14 and v3.7.14 [Trong Nghia Nguyen]
> 
> ## contracts-2.0.18
> ### (2022-10-05)
> 
> * Switch from balenaCI to flowzone [Trong Nghia Nguyen]
> 
</details>

* Update build and deploy workflow to v0.0.12 [Alex Gonzalez]
* Update layers/meta-balena to 0bc9280eb23161e5897260dc4555062789540b81 [renovate[bot]]

# v2.105.8
## (2022-10-11)


<details>
<summary> Update layers/meta-balena to ee77950ea892204938cf5681c9550952b423ede0 [renovate[bot]] </summary>

> ## meta-balena-2.105.8
> ### (2022-10-11)
> 
> * meta-balena-thud: Enable GOCACHE [Alex Gonzalez]
> 
> ## meta-balena-2.105.7
> ### (2022-10-06)
> 
> * Update balena-os/balena-supervisor to v14.2.8 [renovate[bot]]
> 
> ## meta-balena-2.105.6
> ### (2022-10-06)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4482393 [renovate[bot]] </summary>
> 
>> ### leviathan-2.9.9
>> #### (2022-10-05)
>> 
>> * Revert "worker: Pin to stable release 2.5.10 prior to md support" [Kyle Harding]
>> 
>> ### leviathan-2.9.8
>> #### (2022-10-05)
>> 
>> * Switch to Flowzone for CI [Kyle Harding]
>> * Remove leftover balena.yml file [Kyle Harding]
>> 
> </details>
> 
> 
> ## meta-balena-2.105.5
> ### (2022-10-01)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to a2079bd [renovate[bot]] </summary>
> 
>> ### leviathan-2.9.7
>> #### (Invalid date)
>> 
>> * Splie interface name into config [rcooke-warwick]
>> * core: Specify wireless interface name for the 243390 device type [Alexandru Costache]
>> 
> </details>
> 
> 
> ## meta-balena-2.105.4
> ### (2022-10-01)
> 
> * Update balena-os/balena-supervisor to v14.2.7 [renovate[bot]]
> 
> ## meta-balena-2.105.3
> ### (Invalid date)
> 
> * flowzone: Run also for pull requests into ESR branches [Alex Gonzalez]
> * Switch from balenaCI to flowzone [Pagan Gazzard]
> 
</details>

# v2.105.2+rev1
## (2022-09-27)


<details>
<summary> Update contracts to 766eb7591fe2b2f2cbc36af68d58627057f38193 [renovate[bot]] </summary>

> ## contracts-2.0.17
> ### (2022-09-27)
> 
> * Add node v18.9.1, v16.17.1 and v14.20.1 [Trong Nghia Nguyen]
> * Add Golang v1.19.1 and v1.18.6 [Trong Nghia Nguyen]
> 
</details>

# v2.105.2
## (2022-09-22)


<details>
<summary> Update layers/meta-balena to d17b08668a56aa67c7b55594c3c910e66fbd4baf [renovate[bot]] </summary>

> ## meta-balena-2.105.2
> ### (2022-09-22)
> 
> * contributing-device-support.md: Clarify repo set-up in balenaOS org [Florin Sarbu]
> 
</details>

# v2.105.1
## (2022-09-21)


<details>
<summary> Update layers/meta-balena to ce91b3f1807f5dc1d1ee861a164957215757d8a0 [renovate[bot]] </summary>

> ## meta-balena-2.105.1
> ### (2022-09-21)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 15d608b [renovate[bot]] </summary>
> 
>> ### leviathan-2.9.6
>> #### (2022-09-21)
>> 
>> * core/contracts: bump contracts to v2.0.16 [Alexandru Costache]
>> 
> </details>
> 
> 
</details>

# v2.105.0+rev1
## (2022-09-21)


<details>
<summary> Update contracts to f2ace726406411ac4202d114ec8264a1a2c7af97 [renovate[bot]] </summary>

> ## contracts-2.0.16
> ### (2022-09-21)
> 
> * hw.device-type: Remove led for RockPro64 [Alexandru Costache]
> 
</details>

# v2.105.0
## (2022-09-21)


<details>
<summary> Update layers/meta-balena to d767299d6d830f3c310a691ca8b5fc543a4215e5 [renovate[bot]] </summary>

> ## meta-balena-2.105.0
> ### (2022-09-20)
> 
> * Update balena-os/balena-supervisor to v14.2.0 [renovate[bot]]
> 
</details>

# v2.104.1
## (2022-09-20)


<details>
<summary> Update layers/meta-balena to 226aa0d60a8e7d69ae2b17c5bc3efff1559a6bda [renovate[bot]] </summary>

> ## meta-balena-2.104.1
> ### (2022-09-20)
> 
> * balena: remove kernel-module-nf-nat-native dependency for host build [Alexandru Costache]
> 
</details>

# v2.104.0
## (2022-09-20)


<details>
<summary> Update layers/meta-balena to 09435bc8b96abc8fcd245eaa5e1ead0fe626cae5 [renovate[bot]] </summary>

> ## meta-balena-2.104.0
> ### (2022-09-19)
> 
> * Update balena-os/balena-supervisor to v14.1.1 [renovate[bot]]
> 
> ## meta-balena-2.103.5
> ### (2022-09-19)
> 
> * Update balena-os/balena-supervisor to v14.0.25 [renovate[bot]]
> 
</details>


<details>
<summary> Update layers/meta-balena to 0dc61866fa0970f997f60955ab1a4c3dd48783a5 [renovate[bot]] </summary>

> ## meta-balena-2.104.0
> ### (2022-09-19)
> 
> * Update balena-os/balena-supervisor to v14.1.1 [renovate[bot]]
> 
> ## meta-balena-2.103.5
> ### (2022-09-19)
> 
> * Update balena-os/balena-supervisor to v14.0.25 [renovate[bot]]
> 
</details>

# v2.103.3
## (2022-09-16)


<details>
<summary> Update layers/meta-balena to a17b3251407b74e424a6bcf7850783975c366cf0 [renovate[bot]] </summary>

> ## meta-balena-2.103.3
> ### (2022-09-15)
> 
> * resin-init-flasher: skip array members not matching a named array [Joseph Kogut]
> * resin-init-flasher: support pattern matching of devices [Joseph Kogut]
> 
</details>


<details>
<summary> Update layers/meta-balena to 81b94e873538faf4684977bafc501d3565288751 [renovate[bot]] </summary>

> ## meta-balena-2.103.3
> ### (2022-09-15)
> 
> * resin-init-flasher: skip array members not matching a named array [Joseph Kogut]
> * resin-init-flasher: support pattern matching of devices [Joseph Kogut]
> 
</details>

* Update contracts to 7ea918011dc38f509a7ae3bce30c3391bc839dd9 [renovate[bot]]

# v2.103.1
## (2022-09-14)


<details>
<summary> Update layers/meta-balena to 2f207a3dbc3f142d4d1e0b9fdbd6136bcfb40dac [renovate[bot]] </summary>

> ## meta-balena-2.103.1
> ### (2022-09-13)
> 
> * tests: os: only do hdmi test if has capture device [rcooke-warwick]
> 
</details>

# v2.103.0
## (2022-09-12)


<details>
<summary> Update layers/meta-balena to d9b45ab299777f08e8384a1e4b29c7ee4ef7822c [renovate[bot]] </summary>

> ## meta-balena-2.103.0
> ### (2022-09-12)
> 
> * README: Add kirkstone support [Alex Gonzalez]
> * layer.conf: Add kirkstone support [Alex Gonzalez]
> * kernel-balena-noimage: Remove kernel-image packages from image [Alex Gonzalez]
> * meta-balena-kirkstone: plymouth: Adapt custom patches [Alex Gonzalez]
> * meta-balena-kirkstone: systemd: Ammend patches to remove fuzziness warning [Alex Gonzalez]
> * meta-balena-kirkstone: replace honister with kirkstone [Alex Gonzalez]
> * meta-balena-kirkstone: use upstream kernel-devsrc recipe [Alex Gonzalez]
> * meta-balena-kirkstone: use the procps recipe from upstream [Alex Gonzalez]
> * meta-balena-kirkstone: Add kirkstone integration layer [Alex Gonzalez]
> * classes: image-balena: Fix journal blocks calculation [Alex Gonzalez]
> * packagegroup-resin: Move libnss-ato out of packagegroup to avoid build error [Alex Gonzalez]
> * openvpn: update to version 2.5.6 [Alex Gonzalez]
> * balena-supervisor: Allow network use in install task [Alex Gonzalez]
> * docker-disk: Allow compile task to use network [Alex Gonzalez]
> * chrony: update to version 4.1 to match kirkstone's version [Alex Gonzalez]
> * os-config: Adapt to kirkstone [Alex Gonzalez]
> * healthdog: Adapt to kirkstone [Alex Gonzalez]
> * compatibility: Do not update tpm2-tss below Dunfell [Alex Gonzalez]
> * tpm2-tss: update to kirkstone [Alex Gonzalez]
> * tpm2-tools: update to kirkstone [Alex Gonzalez]
> * tpm2-abrmd: update to kirkstone [Alex Gonzalez]
> * meta-balena-common: Assure all recipes have branch and protocol in SRC_URI [Alex Gonzalez]
> * bluez5: update to 5.64 [Alex Gonzalez]
> * efi-tools: Replace SSTATE_DUPWHITELIST with SSTATE_ALLOW_OVERLAP_FILES [Alex Gonzalez]
> 
</details>

# v2.102.6
## (2022-09-07)


<details>
<summary> Update layers/meta-balena to 6e63144eb5d665dc51958e0aa791256c48cc0522 [renovate[bot]] </summary>

> ## meta-balena-2.102.6
> ### (2022-09-07)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 7fe3c5f [renovate[bot]] </summary>
> 
>> ### leviathan-2.8.4
>> #### (2022-09-07)
>> 
>> * core: Copy all files/directories except those in dockerignore [Kyle Harding]
>> * core: Move contracts submodule back to original path [Kyle Harding]
>> 
>> ### leviathan-2.8.3
>> #### (2022-09-07)
>> 
>> * patch: Migrate away from config package [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.8.2
>> #### (2022-09-06)
>> 
>> * worker: Pin to stable release 2.5.10 prior to md support [Kyle Harding]
>> 
>> ### leviathan-2.8.1
>> #### (2022-09-03)
>> 
>> * patch: Fix contracts name [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.8.0
>> #### (2022-08-26)
>> 
>> * patch: Accept 429 HTTP codes using config file [Vipul Gupta (@vipulgupta2048)]
>> * minor: Add support for Private Contracts [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.7.4
>> #### (2022-08-24)
>> 
>> * Fix "Declaration emit" error during `npm run docs` [Leandro Motta Barros]
>> 
> </details>
> 
> 
> ## meta-balena-2.102.5
> ### (2022-09-06)
> 
> * patch: Add package-lock.json files for tests [Vipul Gupta (@vipulgupta2048)]
> 
</details>

# v2.102.4+rev1
## (2022-09-06)


<details>
<summary> Update contracts to e7520599758cae5f507d7189a3415e95e2ff0309 [renovate[bot]] </summary>

> ## contracts-2.0.14
> ### (2022-09-06)
> 
> * Add node v18.8.0 [Trong Nghia Nguyen]
> 
</details>

# v2.102.4
## (2022-09-03)


<details>
<summary> Update layers/meta-balena to 608994976c4d5d4f1f4558245f6abc375ac0c0c7 [renovate[bot]] </summary>

> ## meta-balena-2.102.4
> ### (Invalid date)
> 
> * udev: run resin-update-state after md assemble [Joseph Kogut]
> * resin_update_state_probe: do not skip md devices [Joseph Kogut]
> 
</details>

# v2.102.3
## (2022-08-30)


<details>
<summary> Update layers/meta-balena to a24e52592b2fbc1c60e6a6fc39c61470219f61b1 [renovate[bot]] </summary>

> ## meta-balena-2.102.3
> ### (Invalid date)
> 
> * renovate: Restore default commit body [Kyle Harding]
> 
> ## meta-balena-2.102.2
> ### (2022-08-29)
> 
> * Renovate: Fix package rules for balena supervisor [Kyle Harding]
> 
</details>

# v2.102.1
## (2022-08-29)


<details>
<summary> Update layers/meta-balena to 59f3caaab340bf15bf562b60e1f7315c437e1297 [renovate[bot]] </summary>

> ## meta-balena-2.102.1
> ### (2022-08-29)
> 
> * meta-balena-thud: initramfs: Fix building with latest meta-balena [Alex Gonzalez]
> 
</details>

* Update contracts to 3bd4b2097a2796afc9a56a580e555982aad4f10b [renovate[bot]]

# v2.102.0
## (2022-08-26)


<details>
<summary> Update layers/meta-balena to 09dd67ef6a3abd1e9048bb39a2b9a02dc3af18c3 [renovate[bot]] </summary>

> ## meta-balena-2.102.0
> ### (2022-08-25)
> 
> * meta-balena-common: distro: Add rust preferred versions [Alex Gonzalez]
> * meta-balena-common: os-config: Update to v1.2.11 [Alex Gonzalez]
> * meta-balena-integration: Replace parallel_make_argument() [Alex Gonzalez]
> * meta-balena-integration: Update cmake for versions below Zeus [Alex Gonzalez]
> * meta-balena-rust: Add condition check for parallel_make_argument() use [Alex Gonzalez]
> * meta-balena-rust: Provide crate fetcher for Yocto versions without it [Alex Gonzalez]
> * meta-balena-rust: Modify to use without oe.rust.arch_to_rust_arch() support [Alex Gonzalez]
> * meta-balena-rust: Add rust recipes to keep the rust version a distribution config [Alex Gonzalez]
> * meta-balena-rust: Add compatibility layer [Alex Gonzalez]
> 
</details>

# v2.101.11
## (2022-08-25)


<details>
<summary> Update layers/meta-balena to 094cc1766365844e9e4dcf46f4f247cad0231715 [renovate[bot]] </summary>

> ## meta-balena-2.101.11
> ### (2022-08-24)
> 
> * renovate: Fix nested changelogs and change-type for SV updates [Kyle Harding]
> 
</details>

# v2.101.10
## (2022-08-23)


<details>
<summary> Update layers/meta-balena to a1084cfc437eb601cbb9f3de7822d916e08351de [renovate[bot]] </summary>

> ## meta-balena-2.101.10
> ### (2022-08-23)
> 
> * meta-resin-sumo: linux-firmware: Move to a location included in BBPATH [Alex Gonzalez]
> * meta-resin-sumo: use v1.14.2 [Alex Gonzalez]
> * meta-resin-sumo: libqmi: Use v1.26.0 [Alex Gonzalez]
> * meta-resin-sumo: libmbim: use v 1.24.2 [Alex Gonzalez]
> * balena: Disable GOCACHE [Alex Gonzalez]
> 
</details>

# v2.101.9
## (2022-08-23)


<details>
<summary> Update layers/meta-balena to f2de8e3d438671ac740bfa2119ab881afc5d2101 [renovate[bot]] </summary>

> ## meta-balena-2.101.9
> ### (2022-08-23)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to f7533c1 [renovate[bot]] </summary>
> 
>> ### leviathan-2.7.3
>> #### (2022-08-16)
>> 
>> * compose: qemu: enable loopback and metadata devices [Joseph Kogut]
>> 
> </details>
> 
> 
</details>

# v2.101.8
## (2022-08-23)


<details>
<summary> Update layers/meta-balena to ab80d0fbfbd28e10b7aa14739203a680d37815bd [renovate[bot]] </summary>

> ## meta-balena-2.101.8
> ### (2022-08-23)
> 
> * Update balena-io/balena-supervisor to v14.0.14 [renovate[bot]]
> 
</details>

* Update contracts to 39a79c43f1b8ab4426d7a9c1cdeb9a9514101061 [renovate[bot]]

<details>
<summary> Update layers/meta-balena to 61b53fbb8b667de54707cc6aa94fd79674958856 [renovate[bot]] </summary>

> ## meta-balena-2.101.8
> ### (2022-08-23)
> 
> * Update balena-io/balena-supervisor to v14.0.14 [renovate[bot]]
> 
</details>

# v2.101.6
## (2022-08-16)


<details>
<summary> Update layers/meta-balena to 7dfa6d2abc3795d47a8a6cdb30bc540ee110e7ee [renovate[bot]] </summary>

> ## meta-balena-2.101.6
> ### (2022-08-15)
> 
> * tests/cloud: fix ssh prod test for physical duts [rcooke-warwick]
> 
</details>

* Modify layer ordering [Alex Gonzalez]

# v2.101.5
## (2022-08-15)


<details>
<summary> Update layers/meta-balena to 771593f49920c4ae0ef101d2328f03f033449a9e [renovate[bot]] </summary>

> ## meta-balena-2.101.5
> ### (2022-08-12)
> 
> * meta-balena-rust: Link to meta-rust [Alex Gonzalez]
> 
</details>

# v2.101.4+rev1
## (2022-08-11)


<details>
<summary> Update balena-yocto-scripts to 99807501efffc8c5034c88361049650a02511a78 [renovate[bot]] </summary>

> ## balena-yocto-scripts-1.19.12
> ### (2022-08-08)
> 
> * barys: Add balena-rust to syntax conversion step [Alex Gonzalez]
> 
</details>

# v2.101.4
## (2022-08-11)


<details>
<summary> Update layers/meta-balena to 9d73da96e59bcbef4b626a090436caefb2834584 [renovate[bot]] </summary>

> ## meta-balena-2.101.4
> ### (2022-08-08)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c2c68d2 [renovate[bot]] </summary>
> 
>> ### leviathan-2.7.2
>> #### (2022-08-05)
>> 
>> * exit with failure if suite doesn't start [rcooke-warwick]
>> 
>> ### leviathan-2.7.1
>> #### (2022-08-02)
>> 
>> * Regenerate docs [Leandro Motta Barros]
>> * Document proper worker config for QEMU workers [Leandro Motta Barros]
>> * Fix a couple of typos in the docs [Leandro Motta Barros]
>> 
>> ### leviathan-2.7.0
>> #### (2022-07-26)
>> 
>> * minor: Add Unstable tests debug feature [Vipul Gupta (@vipulgupta2048)]
>> 
> </details>
> 
> 
</details>

# v2.101.3+rev1
## (2022-08-11)


<details>
<summary> Update contracts to 91807ae538dccedb69877eed28ae6752287e2f21 [renovate[bot]] </summary>

> ## contracts-2.0.11
> ### (2022-08-10)
> 
> * generic-amd64: update logo to be vendor agnostic [Joseph Kogut]
> 
> ## contracts-2.0.10
> ### (2022-08-10)
> 
> * generic-amd64: disable private [Joseph Kogut]
> 
</details>

# v2.101.3
## (2022-08-06)


<details>
<summary> Update layers/meta-balena to afcbee0c5dad04f02ba2a3ecb5d6d7db21f7ebe4 [renovate[bot]] </summary>

> ## meta-balena-2.101.3
> ### (2022-08-05)
> 
> * Update balena-io/balena-supervisor to v14.0.13 [renovate[bot]]
> 
</details>

# v2.101.2+rev1
## (2022-08-05)


<details>
<summary> Update contracts to 3d133659481f38ee1bba63d3835a231c70c11eec [renovate[bot]] </summary>

> ## contracts-2.0.9
> ### (2022-08-04)
> 
> * generic-amd64: match genericx86-64-ext connectivity [Joseph Kogut]
> * generic-amd64: update name to include GPT qualifier [Joseph Kogut]
> * genericx86-64-ext: update name to include MBR qualifier [Joseph Kogut]
> 
</details>

# v2.101.2
## (2022-08-05)


<details>
<summary> Update layers/meta-balena to 3c505918b2cbf72f607a3ccc65cc3853fd3a636e [renovate[bot]] </summary>

> ## meta-balena-2.101.2
> ### (2022-08-05)
> 
> * DRY the HUP smoke tests [Leandro Motta Barros]
> * Check volume contents over HUPs [Leandro Motta Barros]
> 
</details>


<details>
<summary> Update layers/meta-balena to 7a62296718a363abd393107933f30e611ec27d1e [renovate[bot]] </summary>

> ## meta-balena-2.101.2
> ### (2022-08-05)
> 
> * DRY the HUP smoke tests [Leandro Motta Barros]
> * Check volume contents over HUPs [Leandro Motta Barros]
> 
</details>

# v2.101.0+rev1
## (2022-08-03)

* Remove final argument from build and deploy workflow [Alex Gonzalez]
* Update build and deploy workflow to v0.0.9 [Alex Gonzalez]

# v2.101.0
## (2022-08-03)


<details>
<summary> Update layers/meta-balena to c233b4107fc25b08e963e2419b40263409d2de9e [renovate[bot]] </summary>

> ## meta-balena-2.101.0
> ### (2022-07-29)
> 
> * resin-device-register: Use fatrw to access the boot partition [Alex Gonzalez]
> * hostapp-update-hooks: Use fatrw to access the boot partition [Alex Gonzalez]
> * balena-unique-key: Use fatrw to access the boot partition [Alex Gonzalez]
> * balena-rollback: Use fatrw if available [Alex Gonzalez]
> * update-hostapp-extensions: Use fatrw if available [Alex Gonzalez]
> * balena-config-vars: Provide FAT safe filesystem access alternatives [Alex Gonzalez]
> * fatrw: Add recipe [Alex Gonzalez]
> 
> ## meta-balena-2.100.11
> ### (2022-07-25)
> 
> * test: os: chrony: Double the wait for time skew test [Kyle Harding]
> * os: tests: chrony: Wrap disable/enable NTP in test conditions [Kyle Harding]
> * tests: os: Add helper to write or remove properties in config.json [Kyle Harding]
> 
> ## meta-balena-2.100.10
> ### (2022-07-24)
> 
> * tests: cloud: preload: fix no-return-await [Joseph Kogut]
> * tests: cloud: preload: reduce waitUntil interval [Joseph Kogut]
> * tests: cloud: multicontainer: reduce waitUntil interval [Joseph Kogut]
> 
> ## meta-balena-2.100.9
> ### (2022-07-22)
> 
> * tests: os: engine-socket - wait for response [rcooke-warwick]
> 
> ## meta-balena-2.100.8
> ### (2022-07-21)
> 
> * tests/os: Add 243390 unmanged Wifi HATs tests from testLodge [Alexandru Costache]
> 
> ## meta-balena-2.100.7
> ### (2022-07-21)
> 
> * tests: hup: Clear inactive storage partition before HUP [Kyle Harding]
> * tests: hup: Add root partition tests [Kyle Harding]
> * tests: hup: Replace custom steps with tests and verify exit code [Kyle Harding]
> * tests: hup: Wait for rollback files to be removed or created [Kyle Harding]
> 
> ## meta-balena-2.100.6
> ### (2022-07-21)
> 
> * balena-config-vars: Do not use cache in flasher images [Alex Gonzalez]
> 
> ## meta-balena-2.100.5
> ### (2022-07-21)
> 
> * Update balena-io/balena-supervisor to v14.0.12 [renovate[bot]]
> 
> ## meta-balena-2.100.4
> ### (2022-07-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to d3c6489 [renovate[bot]] </summary>
> 
>> ### leviathan-2.6.8
>> #### (2022-07-20)
>> 
>> * core: Reduce logging in failed SSH attempts [Kyle Harding]
>> 
>> ### leviathan-2.6.7
>> #### (2022-07-18)
>> 
>> * Revert "patch: Increase timeout for worker connections" [Kyle Harding]
>> * core: Update node-tap to 14.10.8 [Kyle Harding]
>> 
> </details>
> 
> 
> ## meta-balena-2.100.3
> ### (2022-07-20)
> 
> * tests: ssh-auth: Rework to prevent race conditions [Kyle Harding]
> 
> ## meta-balena-2.100.2
> ### (2022-07-15)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to c2755a1 [renovate[bot]] </summary>
> 
>> ### leviathan-2.6.6
>> #### (2022-07-15)
>> 
>> * core: worker: add retryOptions to executeCommand methods [Joseph Kogut]
>> 
> </details>
> 
> 
> ## meta-balena-2.100.1
> ### (2022-07-15)
> 
> * tests: cloud: fix production mode ssh test [Joseph Kogut]
> 
</details>

# v2.100.0+rev4
## (2022-08-03)


<details>
<summary> Update balena-yocto-scripts to 09e4514953fed499a69c224b47969fd2c3fb7ab8 [renovate[bot]] </summary>

> ## balena-yocto-scripts-1.19.11
> ### (2022-07-25)
> 
> * balena-api: On hostapp creation, set class to app [Alex Gonzalez]
> 
</details>

# v2.100.0+rev3
## (2022-08-03)


<details>
<summary> Update contracts to b48eaf24e3b0cf67116e4adbe1a12d349825fda5 [renovate[bot]] </summary>

> ## contracts-2.0.8
> ### (2022-08-03)
> 
> * Update dotnet contract to latest v6.x and v3.x [Trong Nghia Nguyen]
> * Add node v18.7.0 [Trong Nghia Nguyen]
> 
</details>

# v2.100.0+rev2
## (2022-07-27)


<details>
<summary> Update contracts to 9db49d2fbb34542f53bf496135c32cccf5df487c [renovate[bot]] </summary>

> ## contracts-2.0.7
> ### (2022-07-19)
> 
> * hw.device-type: fix tdpzu9 device name [Francois]
> 
> ## contracts-2.0.6
> ### (2022-07-17)
> 
> * hw.device-type: Add correct tdpzu9 board [Florin Sarbu]
> 
</details>

# v2.100.0+rev1
## (2022-07-14)


<details>
<summary> Update contracts to e6f7ecd2977facdc5ee141b4bb7dc2719001df45 [renovate[bot]] </summary>

> ## contracts-2.0.5
> ### (2022-07-14)
> 
> * Add node v18.6.0 [Trong Nghia Nguyen]
> * Add golang v1.8.4 and v1.17.12 [Trong Nghia Nguyen]
> * Add node v18.5.0 v16.16.0 and v14.20.0 [Trong Nghia Nguyen]
> * Remove Debian Stretch as it is EOL [Trong Nghia Nguyen]
> 
> ## contracts-2.0.4
> ### (2022-06-21)
> 
> * Add libffi3.4 linked python binaries [Trong Nghia Nguyen]
> 
> ## contracts-2.0.3
> ### (2022-06-13)
> 
> * Add Python v3.10.5 and v3.9.13 [Trong Nghia Nguyen]
> * Add support for Alpine Linux 3.16 [Trong Nghia Nguyen]
> * Add support for Ubuntu Jammy and Kinetic [Trong Nghia Nguyen]
> 
</details>

# v2.100.0
## (2022-07-14)


<details>
<summary> Update layers/meta-balena to d824f26f501ed881ae048c709f14792ee8d657ca [renovate[bot]] </summary>

> ## meta-balena-2.100.0
> ### (2022-07-14)
> 
> * docs: Add configuration overview [Alex Gonzalez]
> * Create empty configuration units [Alex Gonzalez]
> * Make configuration units storage path a distro setting [Alex Gonzalez]
> * balena-configurable: Generate initial unit configuration file [Alex Gonzalez]
> * balena-units-conf: Add script to generate configuration units [Alex Gonzalez]
> * balena-units-conf: Rename configuration directory [Alex Gonzalez]
> * balena-units-conf: Process static configuration unit files at build time [Alex Gonzalez]
> * os-helpers-config: Extract functions from os-config-json to helper file [Alex Gonzalez]
> * os-helpers: Rename os-helpers-devmode to os-helpers-config [Alex Gonzalez]
> * balena-config-vars: Split static defaults into a different file [Alex Gonzalez]
> * os-config-json: Log configuration changes [Alex Gonzalez]
> * os-config-json: Recreate environment cache file [Alex Gonzalez]
> * balena-config-vars: Cache environment in memory file [Alex Gonzalez]
> 
> ## meta-balena-2.99.30
> ### (2022-07-14)
> 
> * Update backport for current being 2.98.x [Alex Gonzalez]
> 
> ## meta-balena-2.99.29
> ### (2022-07-14)
> 
> * Update balena-io/balena-supervisor to v14.0.10 [renovate[bot]]
> 
> ## meta-balena-2.99.28
> ### (2022-07-13)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to d57299a [renovate[bot]] </summary>
> 
>> ### leviathan-2.6.5
>> #### (2022-07-12)
>> 
>> * core: Reduce the interval for sdk.executeCommandInHostOS [Kyle Harding]
>> * Revert "reduce ssh retries" [Kyle Harding]
>> 
>> ### leviathan-2.6.4
>> #### (2022-07-07)
>> 
>> * remove parallel suites across multiple workers [rcooke-warwick]
>> 
>> ### leviathan-2.6.3
>> #### (2022-07-06)
>> 
>> * reduce ssh retries [rcooke-warwick]
>> 
>> ### leviathan-2.6.2
>> #### (2022-07-04)
>> 
>> * Makefile: Fix unique container names when running on Jenkins [Kyle Harding]
>> * Makefile: Ignore failures when cleaning up [Kyle Harding]
>> 
>> ### leviathan-2.6.1
>> #### (2022-07-01)
>> 
>> * patch: Remove testing step of purging old volumes [Kyle Harding]
>> * patch: Increase timeout for worker connections [Kyle Harding]
>> 
>> ### leviathan-2.6.0
>> #### (Invalid date)
>> 
>> * minor: Improve e2e serial test for Leviathan v2 [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.5.7
>> #### (Invalid date)
>> 
>> * patch: Limit e2e execution time to 2 hours [Kyle Harding]
>> 
>> ### leviathan-2.5.6
>> #### (Invalid date)
>> 
>> * patch: Use ubuntu-latest GH runners for e2e [Kyle Harding]
>> 
> </details>
> 
> 
> ## meta-balena-2.99.27
> ### (Invalid date)
> 
> * tests: os: fingerprint: fix errant promise [Joseph Kogut]
> 
> ## meta-balena-2.99.26
> ### (2022-06-29)
> 
> * tests: cloud: Wait for random triggers to be updated [Kyle Harding]
> 
> ## meta-balena-2.99.25
> ### (2022-06-28)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4fe9b19 [renovate[bot]] </summary>
> 
>> ### leviathan-2.5.5
>> #### (2022-06-24)
>> 
>> * github: Run e2e tests via github actions [Kyle Harding]
>> * make: Clean local volumes before running tests [Kyle Harding]
>> * worker: Pin worker image to latest by default [Kyle Harding]
>> * e2e: Update e2e suite config to support testbots [Kyle Harding]
>> 
> </details>
> 
> 
> ## meta-balena-2.99.24
> ### (2022-06-28)
> 
> * tests: Increase delay when testing randomized timers [Kyle Harding]
> 
> ## meta-balena-2.99.23
> ### (2022-06-27)
> 
> * Update: update balena-io/balena-supervisor to v14.0.8 [renovate[bot]]
> 
> ## meta-balena-2.99.22
> ### (2022-06-27)
> 
> * balena-supervisor: Replace BOOT_MOUNTPOINT with BALENA_BOOT_MOUNTPOINT [Alex Gonzalez]
> * balena-config-vars: Remove BOOT_MOUNTPOINT from configuration environment [Alex Gonzalez]
> 
> ## meta-balena-2.99.21
> ### (2022-06-27)
> 
> * balena-config-vars: Do not use systemctl to list unit files [Alex Gonzalez]
> 
> ## meta-balena-2.99.20
> ### (2022-06-24)
> 
> * tests: os: make apiKey an optional parameter [Joseph Kogut]
> 
> ## meta-balena-2.99.19
> ### (2022-06-24)
> 
> * tests: os: purge-data: reduce intervals in waitUntil [Joseph Kogut]
> 
> ## meta-balena-2.99.18
> ### (2022-06-23)
> 
> * tests: os: config-json: fix race in udevRules test [Joseph Kogut]
> 
> ## meta-balena-2.99.17
> ### (2022-06-22)
> 
> * Update balena-io/balena-supervisor to v14.0.7 [renovate[bot]]
> 
> ## meta-balena-2.99.16
> ### (2022-06-22)
> 
> * tests: os: modem: reduce time taken scanning for modems [Joseph Kogut]
> 
> ## meta-balena-2.99.15
> ### (2022-06-21)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 9e0ab34 [renovate[bot]] </summary>
> 
>> ### leviathan-2.5.4
>> #### (2022-06-17)
>> 
>> * core: worker: simplify rebootDut [Joseph Kogut]
>> * core: worker: reduce interval in executeCommandInHostOS [Joseph Kogut]
>> 
> </details>
> 
> 
> ## meta-balena-2.99.14
> ### (2022-06-21)
> 
> * tests: os: chrony: simplify error handling [Joseph Kogut]
> * tests: os: chrony: use waitForServiceState [Joseph Kogut]
> * tests: os: chrony: block NTP by disabling DNS resolution [Joseph Kogut]
> 
> ## meta-balena-2.99.13
> ### (2022-06-21)
> 
> * Update balena-io/balena-supervisor to v14 [renovate[bot]]
> 
> ## meta-balena-2.99.12
> ### (2022-06-20)
> 
> * renovate: Add regex manager for balena-supervisor [Kyle Harding]
> 
> ## meta-balena-2.99.11
> ### (2022-06-20)
> 
> * tests: cloud: check preloaded app starts w/o api [rcooke-warwick]
> 
> ## meta-balena-2.99.10
> ### (2022-06-18)
> 
> * Update backport for current being 2.88.x [Alex Gonzalez]
> 
> ## meta-balena-2.99.9
> ### (2022-06-17)
> 
> * hostapp-update-hooks: Rework bootfiles blacklist [Florin Sarbu]
> 
> ## meta-balena-2.99.8
> ### (2022-06-17)
> 
> * base-files: Fix syntax in mdns.allow addition [Alex Gonzalez]
> * efitools: Fix append syntax [Alex Gonzalez]
> 
> ## meta-balena-2.99.7
> ### (2022-06-17)
> 
> * resindataexpander: Move get_part_table_type to os-helpers-fs [Michal Toman]
> 
> ## meta-balena-2.99.6
> ### (2022-06-17)
> 
> * balena-efi.service: Mount if /mnt/boot/EFI is a symlink [Michal Toman]
> 
> ## meta-balena-2.99.5
> ### (2022-06-17)
> 
> * grub-efi: disable shim_lock when in secure boot mode [Michal Toman]
> 
> ## meta-balena-2.99.4
> ### (2022-06-16)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 6934150 [Renovate Bot] </summary>
> 
>> ### leviathan-2.5.3
>> #### (2022-06-16)
>> 
>> * patch: Fix failFast options [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.5.2
>> #### (2022-06-15)
>> 
>> * core: worker: handle all local connections the same [Joseph Kogut]
>> 
>> ### leviathan-2.5.1
>> #### (2022-06-14)
>> 
>> * core: catch ssh errors correctly [rcooke-warwick]
>> 
>> ### leviathan-2.5.0
>> #### (2022-06-13)
>> 
>> * make: Disable buildkit and add --pull to worker flags [Kyle Harding]
>> * patch: Replace worker Dockerfile with bh.cr reference [Kyle Harding]
>> * patch: Remove testbot worker compose file [Kyle Harding]
>> * patch: Remove balena-ci workflow for deploying to rigs [Kyle Harding]
>> * Remove worker references from package.json [Kyle Harding]
>> * Remove worker source files [Kyle Harding]
>> 
> </details>
> 
> 
> ## meta-balena-2.99.3
> ### (2022-06-16)
> 
> * tests: os: Run os suite before hup and cloud [Kyle Harding]
> * tests: os: Refactor config-json tests to wait for passing results [Kyle Harding]
> * tests: os: chrony: Avoid conflicts with supervisor firewall [Kyle Harding]
> 
> ## meta-balena-2.99.2
> ### (2022-06-13)
> 
> * tests: os: chrony: reduce retry interval [Joseph Kogut]
> 
> ## meta-balena-2.99.1
> ### (2022-06-11)
> 
> * tests: hup: gzip hostapp before transfer to DUT [rcooke-warwick]
> 
> ## meta-balena-2.99.0
> ### (2022-06-10)
> 
> * chronyd: Add time synchronization healthcheck [Alex Gonzalez]
> 
> ## meta-balena-2.98.45
> ### (2022-06-09)
> 
> * tests: os: chrony: fix formatting of this.worker [Joseph Kogut]
> * tests: os: chrony: reduce delays and retries [Joseph Kogut]
> 
> ## meta-balena-2.98.44
> ### (2022-06-09)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to ea72650 [Renovate Bot] </summary>
> 
>> ### leviathan-2.4.1
>> #### (2022-06-09)
>> 
>> * catch error in executeCommandInhostOs [rcooke-warwick]
>> 
>> ### leviathan-2.4.0
>> #### (2022-06-07)
>> 
>> * get ssh to work with ed25519 algorithm [rcooke-warwick]
>> 
> </details>
> 
> 
> ## meta-balena-2.98.43
> ### (2022-06-09)
> 
> * tests: cloud: update container names [rcooke-warwick]
> 
</details>

# v2.98.42+rev2
## (2022-07-14)


<details>
<summary> Update balena-yocto-scripts to 5e003d52ac8e118af3cce662362d45f780ade704 [renovate[bot]] </summary>

> ## balena-yocto-scripts-1.19.10
> ### (2022-06-29)
> 
> * balena-deploy: Use balena-img instead of resin-img [Alex Gonzalez]
> * Global rename from dockerhub resin to balena accounts [Alex Gonzalez]
> * automation: Stop deploying images to dockerhub [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.19.9
> ### (2022-06-28)
> 
> * balena-deploy: pin balena-img to v4.1.2 [Joseph Kogut]
> * balena-deploy: s/resin-img/balena-img [Joseph Kogut]
> 
</details>

# v2.98.42+rev1
## (2022-07-12)

* Update build and deploy workflow to support ESR tags [Alex Gonzalez]

# v2.98.42
## (2022-06-07)


<details>
<summary> Update layers/meta-balena to 3a62a83ec12b05377b46d46bee9661b8b6b4a090 [Renovate Bot] </summary>

> ## meta-balena-2.98.42
> ### (2022-06-05)
> 
> * tests:cloud: Register teardown only when DUT is reachable [Florin Sarbu]
> 
> ## meta-balena-2.98.41
> ### (2022-06-05)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 4fbc1b8 [Renovate Bot] </summary>
> 
>> ### leviathan-2.3.10
>> #### (2022-06-05)
>> 
>> * worker: Expose additional QEMU runtime args via docker-compose [Kyle Harding]
>> 
> </details>
> 
> 
</details>

# v2.98.40+rev2
## (2022-06-07)

* Add build and deploy workflow [Alex Gonzalez]

# v2.98.40+rev1
## (2022-06-05)


<details>
<summary> Update contracts to 58bcfbc0b0237177c51db2d7120e61d70e9c415b [Renovate Bot] </summary>

> ## contracts-2.0.2
> ### (2022-06-05)
> 
> * sw.os - hw.device-type: Update Xavier NX SD and Xavier NX eMMC to 32.7.1 [Alexandru Costache]
> 
</details>

# v2.98.40
## (2022-06-04)


<details>
<summary> Update layers/meta-balena to efd8306a7a838b600d2cbf77a4ecfbd30ba9324a [Renovate Bot] </summary>

> ## meta-balena-2.98.40
> ### (2022-06-04)
> 
> * tests: hup: reduce delay between retries [Joseph Kogut]
> 
</details>

# v2.98.39
## (2022-06-04)


<details>
<summary> Update layers/meta-balena to 82f6128a170dd68e671e30278a4f98398f5d1034 [Renovate Bot] </summary>

> ## meta-balena-2.98.39
> ### (2022-06-04)
> 
> * tests: cloud: reduce waitUntil interval [Joseph Kogut]
> 
</details>

# v2.98.38
## (2022-06-04)


<details>
<summary> Update layers/meta-balena to 653c85c0b332b740100c527667df6e184a1482c5 [Renovate Bot] </summary>

> ## meta-balena-2.98.38
> ### (2022-06-03)
> 
> * Added all device support options [Ryan H]
> 
</details>

# v2.98.37
## (2022-06-04)


<details>
<summary> Update layers/meta-balena to bef2872f224d9483910a5cc58110f269faf483c7 [Renovate Bot] </summary>

> ## meta-balena-2.98.37
> ### (2022-06-03)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 8976bdb [Renovate Bot] </summary>
> 
>> ### leviathan-2.3.9
>> #### (2022-06-02)
>> 
>> * core: bump node 12 -> 14 [Joseph Kogut]
>> 
>> ### leviathan-2.3.8
>> #### (2022-06-02)
>> 
>> * core: suiteSubprocess: replace this.state.log w/ console.log [Joseph Kogut]
>> 
> </details>
> 
> 
> ## meta-balena-2.98.36
> ### (2022-06-03)
> 
> * os: waitForServiceState: fix missing rejectionFail [Joseph Kogut]
> 
</details>

# v2.98.35+rev1
## (2022-06-03)


<details>
<summary> Update contracts to bba65f2a1904e5ccc61e25793c8b4be1f02f3942 [Renovate Bot] </summary>

> ## contracts-2.0.1
> ### (2022-06-03)
> 
> * Update QEMU to v7.0.0+balena1 [Trong Nghia Nguyen]
> * Remove the wrapper shim that base images have around sh on first run [Trong Nghia Nguyen]
> * Add golang v1.18.3 and v1.17.11 [Trong Nghia Nguyen]
> * Add node v18.3.0 v17.9.1 and v16.15.1 [Trong Nghia Nguyen]
> 
</details>

# v2.98.35
## (2022-06-02)


<details>
<summary> Update layers/meta-balena to ff147b2a19933df0c16fb37cb7bb294e77caa985 [Renovate Bot] </summary>

> ## meta-balena-2.98.35
> ### (2022-06-02)
> 
> * tests: os: udev: improve formatting [Joseph Kogut]
> * tests: os: udev: use systemd.waitForServiceState [Joseph Kogut]
> 
</details>

# v2.98.34
## (2022-06-01)


<details>
<summary> Update layers/meta-balena to 5bd9f32d3ac9eb7eafb6eca9dd7ccc700fdacea3 [Renovate Bot] </summary>

> ## meta-balena-2.98.34
> ### (2022-06-01)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to b3b1b48 [Renovate Bot] </summary>
> 
>> ### leviathan-2.3.7
>> #### (2022-06-01)
>> 
>> * worker: qemu: remove debug print statements [Joseph Kogut]
>> 
>> ### leviathan-2.3.6
>> #### (2022-05-26)
>> 
>> * core: worker: shorten getDutIp interval [Joseph Kogut]
>> * worker: helpers: memoize resolveLocalTarget [Joseph Kogut]
>> * worker: helpers: resolveLocalTarget: increase timeout [Joseph Kogut]
>> 
> </details>
> 
> 
</details>

* Update balena-yocto-scripts to 8cce34e9763389eb59e4e375c532c81eb592fc1e [Renovate Bot]

# v2.98.33
## (2022-05-28)


<details>
<summary> Update layers/meta-balena to 95c96e0624507fd9701912c67d3ae5ec5dbdf6f9 [Renovate Bot] </summary>

> ## meta-balena-2.98.33
> ### (2022-05-27)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 95649fb [Renovate Bot] </summary>
> 
>> ### leviathan-2.3.5
>> #### (2022-05-25)
>> 
>> * workers: qemu: fix vars path for x86_64 [Joseph Kogut]
>> 
> </details>
> 
> 
</details>

# v2.98.32
## (2022-05-27)


<details>
<summary> Update layers/meta-balena to cc2bc321c33d9c2af1f4566793e16b075e425a7c [Renovate Bot] </summary>

> ## meta-balena-2.98.32
> ### (2022-05-27)
> 
> * supervisor: Update balena-supervisor to v13.1.11 [Felipe Lalanne]
> 
</details>

# v2.98.31+rev1
## (2022-05-27)


<details>
<summary> Update contracts to 35dea15031cf273d469171f81ed24c394332caf5 [Renovate Bot] </summary>

> ## contracts-2.0.0
> ### (2022-05-27)
> 
> * Clean up installation method and add instruction partials [Micah Halter]
> 
</details>

# v2.98.31
## (2022-05-26)


<details>
<summary> Update layers/meta-balena to 7ae427858052ddad086a32a7458e301103d02013 [Renovate Bot] </summary>

> ## meta-balena-2.98.31
> ### (2022-05-26)
> 
> * tests: os: config-json: fix race by waiting for InvocationID change [Joseph Kogut]
> * tests: os: reformat config-json tests [Joseph Kogut]
> 
</details>

# v2.98.30
## (2022-05-26)


<details>
<summary> Update layers/meta-balena to 55903947dc4dbbf7a0a1c5626ba6c8eaa1b09f67 [Renovate Bot] </summary>

> ## meta-balena-2.98.30
> ### (2022-05-24)
> 
> * Remove localMode setting from standalone image configuration [Alex Gonzalez]
> 
</details>

# v2.98.29+rev1
## (2022-05-24)


<details>
<summary> Update contracts to f251e053b36b3a6d14cd022b9745e478dcad9a6a [Renovate Bot] </summary>

> ## contracts-1.13.76
> ### (2022-05-23)
> 
> * sw.os-image: Add balena-image software image [Alex Gonzalez]
> * sw.os: Add balenaOS contract [Alex Gonzalez]
> 
</details>

# v2.98.29
## (2022-05-24)


<details>
<summary> Update layers/meta-balena to c8f7eb1fdd6b342cc816e7b2b7e0c60634de2e87 [Renovate Bot] </summary>

> ## meta-balena-2.98.29
> ### (2022-05-23)
> 
> 
> <details>
> <summary> Update balena-engine to v20.10.17 [Leandro Motta Barros] </summary>
> 
>> ### balena-engine-20.10.17
>> #### (2022-05-17)
>> 
>> * Fix "slice bounds out of range" while applying deltas [Leandro Motta Barros]
>> 
> </details>
> 
> 
</details>

# v2.98.28+rev4
## (2022-05-24)


<details>
<summary> Update balena-yocto-scripts to 7b2a89987f196ec4261d240a88c1790c55b366b0 [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.6
> ### (2022-05-24)
> 
> * balena-lib: Check versions before finalizing [Alex Gonzalez]
> * balena-deploy-block: Do not always finalise on deploy [Alex Gonzalez]
> * balena-deploy-block: Add OS version to contract [Alex Gonzalez]
> * balena-deploy: Generate OS contract if not available [Alex Gonzalez]
> * balena-lib: Build contracts [Alex Gonzalez]
> * Add generate-oscontract script [Alex Gonzalez]
> 
</details>

# v2.98.28+rev3
## (2022-05-21)


<details>
<summary> Update contracts to 6ffb1c8d87c8d0940405cbbc954aa625b4b1f94a [Renovate Bot] </summary>

> ## contracts-1.13.75
> ### (2022-05-21)
> 
> * jetson-xavier-agx: Update L4T in base images [Alexandru Costache]
> 
</details>

# v2.98.28+rev2
## (2022-05-20)


<details>
<summary> Update balena-yocto-scripts to ae2cc2c2a69beec1c39333dd08624e4fec02c6e4 [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.5
> ### (2022-05-19)
> 
> * jenkins_build: Finalize when required [Alex Gonzalez]
> * balena-lib: Finalise release before tagging [Alex Gonzalez]
> * balena-api: Add function to get final state of release [Alex Gonzalez]
> * balena-lib: Extract release finalization as function [Alex Gonzalez]
> * Update balena-cli version to latest [Alex Gonzalez]
> * balena-deploy: Fix header on balena_deploy_block() [Alex Gonzalez]
> 
</details>

# v2.98.28+rev1
## (2022-05-20)

* Add contracts submodule [Alex Gonzalez]

# v2.98.28
## (2022-05-20)


<details>
<summary> Update layers/meta-balena to 7e98e8f49aee1f5538da16ff564c7d8fb009800e [Renovate Bot] </summary>

> ## meta-balena-2.98.28
> ### (2022-05-20)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 727ba9f [Renovate Bot] </summary>
> 
>> ### leviathan-2.3.4
>> #### (2022-05-20)
>> 
>> * worker: qemu: add new qemu firmware paths [Joseph Kogut]
>> * worker: install edk2 firmware for aarch64 [Joseph Kogut]
>> * worker: Change default qemu memory from 2G to 512M [Kyle Harding]
>> * make: Do not assume qemu DUT arch will match the host [Kyle Harding]
>> * make: Allow passed env vars to replace any .env values [Kyle Harding]
>> 
> </details>
> 
> 
</details>

# v2.98.27
## (2022-05-18)


<details>
<summary> Update layers/meta-balena to 7ca0039a8faf417f55cbd72b85a346e6407da04f [Renovate Bot] </summary>

> ## meta-balena-2.98.27
> ### (2022-05-18)
> 
> * patch: Fix heading anchor links in CDS doc index [Vipul Gupta]
> 
</details>

# v2.98.26
## (2022-05-17)


<details>
<summary> Update layers/meta-balena to 5399363b3758860b22ac93a4406d62de5d88b229 [Renovate Bot] </summary>

> ## meta-balena-2.98.26
> ### (2022-05-17)
> 
> * balena-supervisor: Randomize the updater timer period [Alex Gonzalez]
> 
</details>

# v2.98.25+rev1
## (2022-05-17)

* linux-compulab: Fix module version mismatch [Alexandru Costache]

# v2.98.25
## (2022-05-17)


<details>
<summary> Update layers/meta-balena to b6e9352e8784e433c647811d532d7ab3e2ee05e2 [Renovate Bot] </summary>

> ## meta-balena-2.98.25
> ### (2022-05-16)
> 
> * patch: Get CDS doc ready for docs sync [Vipul Gupta]
> * test: os-config: Use common code to wait for service state [Alex Gonzalez]
> 
> ## meta-balena-2.98.24
> ### (2022-05-15)
> 
> * os-config: Randomize the timer period [Alex Gonzalez]
> 
> ## meta-balena-2.98.23
> ### (2022-05-11)
> 
> * linux-firmware: Fix quz-a0-hr-b0 and quz-a0-jf-b0 packaging for compression [Michal Toman]
> 
> ## meta-balena-2.98.22
> ### (2022-05-11)
> 
> 
> <details>
> <summary> Update tests/leviathan digest to 01719b5 [Renovate Bot] </summary>
> 
>> ### leviathan-2.3.3
>> #### (2022-05-09)
>> 
>> * Fixes spelling and grammar in e2e [Alex]
>> 
>> ### leviathan-2.3.2
>> #### (2022-05-02)
>> 
>> * Record environment variables to file for client env [Kyle Harding]
>> 
>> ### leviathan-2.3.1
>> #### (2022-05-02)
>> 
>> * patch: Remove development shortcuts [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.3.0
>> #### (2022-04-29)
>> 
>> * minor: Add support for debug object [Vipul Gupta (@vipulgupta2048)]
>> 
>> ### leviathan-2.2.14
>> #### (2022-04-29)
>> 
>> * patch: Remove Express server port config [Vipul Gupta (@vipulgupta2048)]
>> 
> </details>
> 
> 
> ## meta-balena-2.98.21
> ### (2022-05-11)
> 
> * contributing-device-support.md: Enhance device contribution guide [Florin Sarbu]
> 
> ## meta-balena-2.98.20
> ### (2022-05-10)
> 
> * renovate: Override commit body for meta-balena to Change-type [Kyle Harding]
> * renovate: Remove extra leviathan package rules [Kyle Harding]
> 
> ## meta-balena-2.98.19
> ### (2022-05-10)
> 
> * tests/connectivity: Force proxy tests to use IPv4 [Kyle Harding]
> * tests/connectivity: Fix compose warnings for expected string [Kyle Harding]
> 
> ## meta-balena-2.98.18
> ### (2022-05-10)
> 
> 
> <details>
> <summary> supervisor: Update balena-supervisor to v13.1.6 [Alex Gonzalez] </summary>
> 
>> ### balena-supervisor-13.1.6
>> #### (2022-05-06)
>> 
>> * Avoid splash image failures if image is corrupt [Felipe Lalanne]
>> 
>> ### balena-supervisor-13.1.5
>> #### (2022-05-03)
>> 
>> * Use write + sync when writing configs to /mnt/boot [Felipe Lalanne]
>> 
> </details>
> 
> 
> ## meta-balena-2.98.17
> ### (2022-05-06)
> 
> * renovate: Override default package rules to enable leviathan [Kyle Harding]
> 
> ## meta-balena-2.98.16
> ### (2022-05-05)
> 
> * renovate: Replace tests with tests/suites in default ignorePaths [Kyle Harding]
> 
> ## meta-balena-2.98.15
> ### (2022-05-04)
> 
> * Rename renovate config [Kyle Harding]
> 
> ## meta-balena-2.98.14
> ### (2022-05-04)
> 
> 
> <details>
> <summary> supervisor: Update balena-supervisor to v13.1.4 [Kyle Harding] </summary>
> 
>> ### balena-supervisor-13.1.4
>> #### (2022-04-28)
>> 
>> * Use delay instead of interval to recursively report state [20k-ultra]
>> 
>> ### balena-supervisor-13.1.3
>> #### (2022-04-20)
>> 
>> * Remove in memory storage of started/stopped containers [20k-ultra]
>> * Only start a container once in its lifetime This will ensure the restart policy specified is not violated [20k-ultra]
>> 
>> ### balena-supervisor-13.1.2
>> #### (2022-04-18)
>> 
>> * Explain /v2/state/status's status field in its response [Christina Wang]
>> 
>> ### balena-supervisor-13.1.1
>> #### (2022-04-13)
>> 
>> * Do not fail lockfile cleanup if files do not exist [Felipe Lalanne]
>> 
>> ### balena-supervisor-13.1.0
>> #### (2022-04-12)
>> 
>> * Add lockfile binary and internal lib for interfacing with it [Christina Wang]
>> 
>> ### balena-supervisor-13.0.3
>> #### (2022-04-08)
>> 
>> * Add system id/model support for Compulab IOT-gate [Felipe Lalanne]
>> 
>> ### balena-supervisor-13.0.2
>> #### (2022-04-08)
>> 
>> * Correctly evaluate downloadProgress when computing current state [20k-ultra]
>> 
>> ### balena-supervisor-13.0.1
>> #### (2022-04-01)
>> 
>> * Fix database migration for legacyApps [Felipe Lalanne]
>> 
>> ### balena-supervisor-13.0.0
>> #### (2022-03-23)
>> 
>> * Add support for GET v3 target state [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.11.43
>> #### (2022-03-21)
>> 
>> * Always add status to image download report [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.11.42
>> #### (2022-03-18)
>> 
>> * Moved test setup into file included for all tests [20k-ultra]
>> 
>> ### balena-supervisor-12.11.41
>> #### (2022-03-16)
>> 
>> * Added PR template doc [20k-ultra]
>> 
>> ### balena-supervisor-12.11.40
>> #### (2022-03-16)
>> 
>> * Only count report connectivity errors for healthcheck [Felipe Lalanne]
>> * update packages for vulnerabilities [20k-ultra]
>> 
>> ### balena-supervisor-12.11.39
>> #### (2022-03-16)
>> 
>> * Move report throttle out of reporting logic [20k-ultra]
>> * Update npm dep sinon to v11.1.2 [20k-ultra]
>> 
> </details>
> 
> 
> ## meta-balena-2.98.13
> ### (2022-05-03)
> 
> * os: tests: optimize connectivity tests [Joseph Kogut]
> 
</details>

# v2.98.12
## (2022-05-17)


<details>
<summary> Update balena-yocto-scripts to v1.19.4 [Alexandru Costache] </summary>

> ## balena-yocto-scripts-1.19.4
> ### (2022-04-28)
> 
> * balena-api.inc: fix 'fatal: unsafe repository' [Florin Sarbu]
> 
</details>

# v2.85.2+rev8
## (2022-04-26)


<details>
<summary> Update balena-yocto-scripts to 13da1d2fd4483ba9a2cf9d3d7146985bbd720c6b [Renovate Bot] </summary>

> ## balena-yocto-scripts-1.19.3
> ### (2022-04-26)
> 
> * balena-lib: fix 445d6d1fcfce97f85ffcfedc0083eb658a734321 [Florin Sarbu]
> 
> ## balena-yocto-scripts-1.19.2
> ### (2022-04-21)
> 
> * balena-lib: fix 'fatal: unsafe repository' [Joseph Kogut]
> 
> ## balena-yocto-scripts-1.19.1
> ### (2022-04-14)
> 
> * deploy: ensure deployRawArtifact is empty instead of null [Joseph Kogut]
> 
> ## balena-yocto-scripts-1.19.0
> ### (2022-04-13)
> 
> * deploy: push image variant artifacts [Joseph Kogut]
> 
> ## balena-yocto-scripts-1.18.0
> ### (2022-04-01)
> 
> * Bump balena-cli to v.Latest [ab77]
> 
> ## balena-yocto-scripts-1.17.12
> ### (2022-03-29)
> 
> * Remove superfluous preload flag [ab77]
> 
> ## balena-yocto-scripts-1.17.11
> ### (2022-03-29)
> 
> * Unattended preload operation [ab77]
> 
> ## balena-yocto-scripts-1.17.10
> ### (2022-03-28)
> 
> * Pass environment to docker [ab77]
> 
> ## balena-yocto-scripts-1.17.9
> ### (2022-03-25)
> 
> * automation: ami: make BALENA_PRELOAD_COMMIT optional [Joseph Kogut]
> 
> ## balena-yocto-scripts-1.17.8
> ### (2022-03-15)
> 
> * balena-deploy: s/resin-flasher/balena-flasher [Joseph Kogut]
> 
> ## balena-yocto-scripts-1.17.7
> ### (2022-03-15)
> 
> * jenkins_generate_ami: surface preload app commit as variable [Joseph Kogut]
> 
> ## balena-yocto-scripts-1.17.6
> ### (2022-03-08)
> 
> * barys: Remove RESINHUP setting [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.17.5
> ### (2022-03-08)
> 
> * balena-deploy: Avoid patching test suites config.js during deploy [Kyle Harding]
> 
> ## balena-yocto-scripts-1.17.4
> ### (2022-03-03)
> 
> * Init and update submodules when switching meta-balena branches [Kyle Harding]
> 
> ## balena-yocto-scripts-1.17.3
> ### (2022-03-02)
> 
> * jenkins_build: Use recurse-submodules when checking out meta-balena [Kyle Harding]
> 
</details>

# v2.85.2+rev7
## (2022-03-29)

* Specify full path in repo.yml upstreams [Alex Gonzalez]
* Add renovate configuration [Alex Gonzalez]

<details>
<summary> Update balena-yocto-scripts to v1.17.2 [Alex Gonzalez] </summary>

> ## balena-yocto-scripts-1.17.2
> ### (2022-02-25)
> 
> * prepare-and-start: Remove balena login [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.17.1
> ### (2022-01-27)
> 
> * balena-deploy.inc: Do no deploy device logo to deprecated endpoint [Florin Sarbu]
> 
</details>

# v2.85.2+rev6
## (2022-01-20)


<details>
<summary> Update balena-yocto-scripts to v1.17.0 [Alex Gonzalez] </summary>

> ## balena-yocto-scripts-1.17.0
> ### (2022-01-20)
> 
> * balena-lib: Fix fetching meta-balena base version [Alex Gonzalez]
> * jenkins_build-block: Use true/false for ESR variable [Alex Gonzalez]
> * balena-deploy-block: Label ESR hostapps [Alex Gonzalez]
> * balena-api: add balena_api_fetch_fleet_tag [Alex Gonzalez]
> * balena-api: Set policy on ESR hostapps [Alex Gonzalez]
> * balena-deploy: Pass ESR variable when creating apps [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.16.4
> ### (2022-01-18)
> 
> * balena-deploy: Deploy passing the latest meta-balena version and not tag [Alex Gonzalez]
> * balena-lib: Add balena_lib_get_meta_balena_base_version [Alex Gonzalez]
> 
</details>

# v2.85.2+rev5
## (2022-01-18)


<details>
<summary> Update balena-yocto-scripts to v1.16.3 [Alex Gonzalez] </summary>

> ## balena-yocto-scripts-1.16.3
> ### (2022-01-17)
> 
> * balena-deploy-block: Check for existing tag only in specific hostapp [Alex Gonzalez]
> 
</details>

# v2.85.2+rev4
## (2022-01-16)


<details>
<summary> Update balena-yocto-scripts to v1.16.2 [Alex Gonzalez] </summary>

> ## balena-yocto-scripts-1.16.2
> ### (2022-01-15)
> 
> * balena-api: Propagate balena API environment, token and OS organization [Alex Gonzalez]
> * balena-build.sh: Propagate balena API environment and token [Alex Gonzalez]
> * prepare-and-start: Propagate balena API environment and token [Alex Gonzalez]
> 
</details>

# v2.85.2+rev3
## (2022-01-12)


<details>
<summary> Update balena-yocto-scripts to v1.16.1 [Alex Gonzalez] </summary>

> ## balena-yocto-scripts-1.16.1
> ### (2022-01-11)
> 
> * revert_overrides: Add intel-quark to architecture overrides [Alex Gonzalez]
> 
</details>

# v2.85.2+rev2
## (2021-12-30)


<details>
<summary> Update balena-yocto-scripts to v1.16.0 [Alex Gonzalez] </summary>

> ## balena-yocto-scripts-1.16.0
> ### (2021-12-30)
> 
> * balena-deploy: Check for file existence before deploying [Alex Gonzalez]
> * balena-deploy-block: Check existence of tag before re-deploying [Alex Gonzalez]
> * balena-api: Add function to check the existence of a release tag [Alex Gonzalez]
> * balena-deploy-block: Finalize releases when deployed [Alex Gonzalez]
> * Accept deployments without balena.yml [Alex Gonzalez]
> * jenkins_generate_ami: Remove variant from image name [Alex Gonzalez]
> * balena-build.sh: Stop building OS variants [Alex Gonzalez]
> * jenkins_build.sh: Remove buildFlavor [Alex Gonzalez]
> * jenkins_build-blocks: Remove variant build option [Alex Gonzalez]
> * balena-deploy: Stop using .dev/.prod variant suffixes [Alex Gonzalez]
> * balena-deploy-block: Stop tagging hostapp releases with variant [Alex Gonzalez]
> * balena-lib: Use externalVersion to match contracts [Alex Gonzalez]
> * jenkins_build: Deploy hostapp like any other block [Alex Gonzalez]
> * jenkins_build-blocks: Separate block build release deployment [Alex Gonzalez]
> * balena-deploy-block: Use release versioning [Alex Gonzalez]
> * jenkins_build: Remove discontinued check [Alex Gonzalez]
> * balena-deploy: Do not deploy discontinued device types [Alex Gonzalez]
> * balena-deploy: Discontinued device types use meta-balena version [Alex Gonzalez]
> * balena-deploy: Adapt balena_deploy_block to release versioning and use it [Alex Gonzalez]
> * balena-build-block: Remove image release [Alex Gonzalez]
> * balena-api: Use release revision for fetchers [Alex Gonzalez]
> * jenkins_build-block: Remove release version API setter [Alex Gonzalez]
> * balena-api: Remove release version API setter [Alex Gonzalez]
> * balena-lib: Use release versioning [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.15.10
> ### (2021-12-02)
> 
> * balena-deploy: Set leviathan networkWireless mode based on device slug [Kyle Harding]
> 
> ## balena-yocto-scripts-1.15.9
> ### (2021-11-26)
> 
> * Substitute the worker types for generic device slugs [Kyle Harding]
> 
> ## balena-yocto-scripts-1.15.8
> ### (2021-11-03)
> 
> * Dockerfile_yocto-build-env: Install Honister host deps [Alexandru Costache]
> 
> ## balena-yocto-scripts-1.15.7
> ### (2021-10-25)
> 
> * jenkins_build.sh: Fix deployment for discontinued device types [Alex Gonzalez]
> * jenkins_build.sh: Remove PRIVATE_DT as it is unused [Alex Gonzalez]
> * jenkins_build.sh: Fix lint warnings [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.15.6
> ### (2021-10-21)
> 
> * balena-generate-ami.sh: wait for boot partition when preloading AMI [Michal Toman]
> 
</details>

# v2.85.2+rev1
## (2021-10-21)


<details>
<summary> Update meta-balena from v2.82.10 to v2.85.2 [Florin Sarbu] </summary>

> ## meta-balena-2.85.2
> ### (2021-09-17)
> 
> 
> <details>
> <summary> Update balena-engine to v19.03.29 [Robert Günzler] </summary>
> 
>> ### balena-engine-19.03.29
>> #### (2021-09-14)
>> 
>> * pkg/storagemigration: use graphdriver/copy.DirCopy [Robert Günzler]
>> 
>> ### balena-engine-19.03.28
>> #### (2021-09-14)
>> 
>> * Prune Jenkinsfile [Robert Günzler]
>> 
>> ### balena-engine-19.03.27
>> #### (2021-09-01)
>> 
>> * Backport platform-detection fixes from containerd [Robert Günzler]
>> 
> </details>
> 
> 
> ## meta-balena-2.85.1
> ### (2021-09-17)
> 
> * Fix typo in OS_DEVELOPMENT distro feature [Kyle Harding]
> * tests: Remove OS variants [Alex Gonzalez]
> 
> ## meta-balena-2.85.0
> ### (2021-09-15)
> 
> * Replace image variants with development mode [Alex Gonzalez]
> 
> <details>
> <summary> balena-supervisor: Update balena-supervisor to v12.10.10 [Alex Gonzalez] </summary>
> 
>> ### balena-supervisor-12.10.10
>> #### (2021-09-07)
>> 
>> * api-keys: Remove os variant parameter for authentication check [Alex Gonzalez]
>> * os-release: Use developmentMode to ascertain OS variant in new releases [Alex Gonzalez]
>> * config: Add developmentMode to schema [Alex Gonzalez]
>> 
>> ### balena-supervisor-12.10.9
>> #### (2021-09-02)
>> 
>> * Update URL to balena-proxy-config source code [Kyle Harding]
>> 
>> ### balena-supervisor-12.10.8
>> #### (2021-09-01)
>> 
>> * Bump path-parse from 1.0.6 to 1.0.7 [dependabot[bot]]
>> 
>> ### balena-supervisor-12.10.7
>> #### (2021-09-01)
>> 
>> * Bump tar from 4.4.13 to 4.4.19 [dependabot[bot]]
>> 
>> ### balena-supervisor-12.10.6
>> #### (2021-09-01)
>> 
>> * Remove "variable list" heading in configuration doc [Miguel Casqueira]
>> 
>> ### balena-supervisor-12.10.5
>> #### (2021-08-31)
>> 
>> * Clean up configurations.md [Miguel Casqueira]
>> 
>> ### balena-supervisor-12.10.4
>> #### (2021-08-31)
>> 
>> * Include issues with downgrading versions in README [Miguel Casqueira]
>> 
> </details>
> 
> * u-boot: Introduce a compile time osdev-image feature [Alex Gonzalez]
> * os-release: Remove image variants information [Alex Gonzalez]
> * Replace DEVELOPMENT_IMAGE and image variants with OS_DEVELOPMENT [Alex Gonzalez]
> * images: Remove debug-tweaks settings. [Alex Gonzalez]
> * openssh: Enable runtime development configuration [Alex Gonzalez]
> * balena-info: Rename from resin-info [Alex Gonzalez]
> * balena: Expose engine socket on development mode [Alex Gonzalez]
> * image-balena: Allow passwordless root logins [Alex Gonzalez]
> * image_balena: Remove "balena" hostname from development images [Alex Gonzalez]
> * systemd: Runtime enablement of serial console [Alex Gonzalez]
> * development-features: Add service for development features runtime management [Alex Gonzalez]
> 
> ## meta-balena-2.84.7
> ### (2021-09-13)
> 
> * hostapp-update-hooks: Fix blacklisted extlinux.conf file path [Alexandru Costache]
> 
> ## meta-balena-2.84.6
> ### (2021-09-11)
> 
> * balena-persistent-logs: add comment and update logging [Mark Corbin]
> * meta-balena: rename resin-persistent-logs [Mark Corbin]
> 
> ## meta-balena-2.84.5
> ### (2021-09-10)
> 
> * tests: led: require led property from device type [Joseph Kogut]
> 
> ## meta-balena-2.84.4
> ### (2021-09-09)
> 
> * tests: Remove reboots from redsocks test cases [Kyle Harding]
> 
> ## meta-balena-2.84.3
> ### (2021-09-09)
> 
> * tests: Prevent failure when journalctl has no logs for some boots [Kyle Harding]
> 
> ## meta-balena-2.84.2
> ### (2021-09-08)
> 
> * contributing-device-support.md: Updates to board support instructions [Florin Sarbu]
> 
> ## meta-balena-2.84.1
> ### (2021-09-05)
> 
> * tests: s/BALENA_MACHINE_NAME/BALENA_ARCH [Joseph Kogut]
> 
> ## meta-balena-2.84.0
> ### (2021-09-03)
> 
> * balena-engine: Enable storage migration [Robert Günzler]
> 
> <details>
> <summary> Update balena-engine to v19.03.26 [Robert Günzler] </summary>
> 
>> ### balena-engine-19.03.26
>> #### (2021-08-31)
>> 
>> * storagemigration: capture failcleanup logs in logfile [Robert Günzler]
>> 
>> ### balena-engine-19.03.25
>> #### (2021-08-20)
>> 
>> * storagemigration: move logic to package [Robert Günzler]
>> 
> </details>
> 
> 
> ## meta-balena-2.83.22
> ### (2021-09-02)
> 
> * tests: remove healthcheck test race condition [rcooke-warwick]
> 
> ## meta-balena-2.83.21
> ### (2021-09-01)
> 
> * tests: Register teardown only when DUT is reachable [rcooke-warwick]
> 
> ## meta-balena-2.83.20
> ### (2021-09-01)
> 
> * tests: Use new Archiver implementation & helpers [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-2.83.19
> ### (2021-09-01)
> 
> * tests: List boots when collecting journal logs in hup suite [Kyle Harding]
> 
> ## meta-balena-2.83.18
> ### (2021-08-31)
> 
> 
> <details>
> <summary> balena-supervisor: Update balena-supervisor to v12.10.3 [Kyle Harding] </summary>
> 
>> ### balena-supervisor-12.10.3
>> #### (2021-08-24)
>> 
>> * Skip restarting services if they are part of conf targets [Kyle Harding]
>> 
>> ### balena-supervisor-12.10.2
>> #### (2021-08-02)
>> 
>> * Removed fire emoji prefix for firewall logs. [peakyDicers]
>> 
>> ### balena-supervisor-12.10.1
>> #### (2021-08-02)
>> 
>> * Fix regression with local mode push [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.10.0
>> #### (2021-07-28)
>> 
>> * Remove comparison based on image, release, and service ids [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.9.6
>> #### (2021-07-26)
>> 
>> * Use tags to track supervised images in docker [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.9.5
>> #### (2021-07-22)
>> 
>> * Log the delta URL that will be downloaded on update [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.9.4
>> #### (2021-07-08)
>> 
>> * Fix db-helper module for tests [Felipe Lalanne]
>> 
> </details>
> 
> 
> ## meta-balena-2.83.17
> ### (2021-08-31)
> 
> * Assign a fixed name to the balena-healthcheck container [Kyle Harding]
> 
> ## meta-balena-2.83.16
> ### (2021-08-31)
> 
> * kernel-modules-headers: Copy module.lds [Alex Gonzalez]
> 
> ## meta-balena-2.83.15
> ### (2021-08-30)
> 
> * kernel-balena: remove global blacklist of btrfs [Joseph Kogut]
> 
> ## meta-balena-2.83.14
> ### (2021-08-26)
> 
> * tests: remove reboot requirement from NTP server test [Mark Corbin]
> * recipes-connectivity: fix auto-update when config.json changes [Mark Corbin]
> 
> ## meta-balena-2.83.13
> ### (2021-08-26)
> 
> * networkmanager: fix hostname race condition [Mark Corbin]
> 
> ## meta-balena-2.83.12
> ### (2021-08-25)
> 
> * tests: remove reboot requirement from hostname test [Mark Corbin]
> * hostname: update system hostname when config.json changes [Mark Corbin]
> 
> ## meta-balena-2.83.11
> ### (2021-08-24)
> 
> * linux-firmware: Use wildcards when selecting files to package [Alex Gonzalez]
> * linux-firmware: Add firmware compression support [Alex Gonzalez]
> * kernel-balena: Support firmware compression from kernel version 5.3 [Alex Gonzalez]
> 
> ## meta-balena-2.83.10
> ### (2021-08-18)
> 
> * kernel-balena: Add function to conditionally configure based on version [Alex Gonzalez]
> * kernel-balena: Split function to get kernel version from source [Alex Gonzalez]
> * kernel-resin: Add as symlink to kernel-balena [Alex Gonzalez]
> * kernel-balena: Replace and deprecate kernel-resin [Alex Gonzalez]
> 
> ## meta-balena-2.83.9
> ### (2021-08-17)
> 
> * recipes-connectivity: improve NTP dispatcher script [Mark Corbin]
> 
> ## meta-balena-2.83.8
> ### (2021-08-17)
> 
> 
> <details>
> <summary> Update balena-engine to v19.03.24 [Alex Gonzalez] </summary>
> 
>> ### balena-engine-19.03.24
>> #### (2021-08-12)
>> 
>> * prevent slice oob access in concatReadSeekCloser [Martin Rauscher]
>> 
> </details>
> 
> 
> ## meta-balena-2.83.7
> ### (2021-08-14)
> 
> * grub: don't package or install bindir utils [Joseph Kogut]
> 
> ## meta-balena-2.83.6
> ### (2021-08-13)
> 
> * balena-os-sysctl: disable user namespacing by default [Joseph Kogut]
> * common: kernel-resin: enable user namespacing [Joseph Kogut]
> 
> ## meta-balena-2.83.5
> ### (2021-08-13)
> 
> * resin-u-boot.bbclass: Make console silencing change more resilient [Florin Sarbu]
> 
> ## meta-balena-2.83.4
> ### (2021-08-11)
> 
> * balena-os: pin linux-firmware to 20210511 from hardknott [Joseph Kogut]
> * linux-firmware: upgrade 20190815 -> 20210511 [Joseph Kogut]
> 
> ## meta-balena-2.83.3
> ### (2021-08-05)
> 
> * supervisor: Consolidate supervisor container removal [Kyle Harding]
> 
> ## meta-balena-2.83.2
> ### (2021-08-05)
> 
> * tests: Fix insecure registry error [Robert Günzler]
> 
> ## meta-balena-2.83.1
> ### (2021-07-31)
> 
> * linux-firmware: package i915 generations separately [Joseph Kogut]
> 
> ## meta-balena-2.83.0
> ### (2021-07-29)
> 
> * Add support for rootfs on MD RAID1 [Michal Toman]
> 
> ## meta-balena-2.82.13
> ### (2021-07-29)
> 
> * tests: Symlink /dev/null instead of copying bash to break services [Michal Toman]
> 
> ## meta-balena-2.82.12
> ### (2021-07-24)
> 
> * common: grub: don't install sbin utils [Joseph Kogut]
> 
> ## meta-balena-2.82.11
> ### (2021-07-21)
> 
> * tests: Remove journalctl line limit from hup suite [Kyle Harding]
> * tests: Enable rollback tests in hup suite [Kyle Harding]
> * tests: Update smoke test conditions [Kyle Harding]
> * tests: Add rollback tests to HUP suite [Kyle Harding]
> * rollback-altboot: Fix minor typo in log message [Kyle Harding]
> 
</details>


<details>
<summary> Update balena-yocto-scripts from v1.14.7 to v1.15.5 [Florin Sarbu] </summary>

> ## balena-yocto-scripts-1.15.5
> ### (2021-10-21)
> 
> * jenkins_generate_ami.sh: Use a shared directory for preloaded image [Michal Toman]
> 
> ## balena-yocto-scripts-1.15.4
> ### (2021-10-20)
> 
> * barys: update development image variables [Mark Corbin]
> 
> ## balena-yocto-scripts-1.15.3
> ### (2021-10-20)
> 
> * jenkins_generate_ami.sh: Preload outside of yocto cache [Michal Toman]
> 
> ## balena-yocto-scripts-1.15.2
> ### (2021-10-01)
> 
> * balena-generate-ami.sh: correctly mount boot partition when injecting SSH key [Michal Toman]
> 
> ## balena-yocto-scripts-1.15.1
> ### (2021-10-01)
> 
> * Update balena-cli to 12.50.1 [Michal Toman]
> 
> ## balena-yocto-scripts-1.15.0
> ### (2021-10-01)
> 
> * jenkins_generate_ami.sh: Use lib function to get arch from config.json [Michal Toman]
> * balena-generate-ami.sh: Look for boot partition by label rather than hardcoding p1 [Michal Toman]
> * balena-generate-ami.sh: Fail if AMI already exists [Michal Toman]
> * balena-generate-ami.sh: sync after writing config.json [Michal Toman]
> * balena-generate-ami.sh: Stick to POSIX-compliant [ instead of [[ [Michal Toman]
> * balena-generate-ami.sh: Remove useless statements [Michal Toman]
> * jenkins_generate_ami.sh: Use architecture as suffix instead of machine name [Michal Toman]
> * jenkins_build.sh: pass MACHINE to jenkins_generate_ami.sh [Michal Toman]
> * AMI automation: Adjust AMI names to be compatible with AWS API [ab77]
> * AMI automation: Correct S3 bucket name and key [ab77]
> * AMI automation: Add a separate container for generaing AMI [Michal Toman]
> * AMI automation: shellcheck and resolve violations [ab77]
> * AMI automation: Use staging env by default [Tomás Tormo]
> * AMI automation: Simplify public ssh addition. Do not use sudo [Tomás Tormo]
> * automation: Generate and publish AMI from the raw balenaOS image [Tomás Tormo]
> 
> ## balena-yocto-scripts-1.14.9
> ### (2021-08-20)
> 
> * balena-deploy: When deploying hostapp default to using slug as name [Alex Gonzalez]
> * balena-api: Do not use balena_lib_resolve_aliases [Alex Gonzalez]
> * balena_lib: Make resolve_aliases local so it is not globally used [Alex Gonzalez]
> 
> ## balena-yocto-scripts-1.14.8
> ### (2021-07-22)
> 
> * Use slug when setting deviceType for leviathan [Kyle Harding]
> 
</details>

# v2.82.10+rev2
## (2021-10-20)

* Add NFSDv3/v4 support [Alex Gonzalez]

# v2.82.10+rev1
## (2021-08-13)


<details>
<summary> Update meta-balena from v2.82.2 to v2.82.10 [Alexandru Costache] </summary>

> ## meta-balena-2.82.10
> ### (2021-07-20)
> 
> * tests: Remove reboot requirement from dnsmasq tests [Kyle Harding]
> 
> ## meta-balena-2.82.9
> ### (2021-07-16)
> 
> * patch: Make OS test suite compatible with current helpers [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-2.82.8
> ### (2021-07-16)
> 
> * kernel-devsrc: Add upstream recipe from hardknott-3.3.1 for dunfell [Florin Sarbu]
> 
> ## meta-balena-2.82.7
> ### (2021-07-15)
> 
> 
> <details>
> <summary> Update balena-engine to v19.03.23 [Leandro Motta Barros] </summary>
> 
>> ### balena-engine-19.03.23
>> #### (2021-07-12)
>> 
>> * Make layer download resuming more resilient [Leandro Motta Barros]
>> 
>> ### balena-engine-19.03.22
>> #### (2021-06-30)
>> 
>> * Drop CODEOWNERS [Robert Günzler]
>> 
>> ### balena-engine-19.03.21
>> #### (2021-06-25)
>> 
>> * Lock destination layers while delta is being processed [Robert Günzler]
>> 
>> ### balena-engine-19.03.20
>> #### (2021-06-17)
>> 
>> * pkg/storagemigration: poperly handle errors during state creation [Robert Günzler]
>> 
>> ### balena-engine-19.03.19
>> #### (2021-06-10)
>> 
>> * pkg/storagemigration: allow writing logs to separate file [Robert Günzler]
>> * storagemigration: defer commit to next start [Robert Günzler]
>> 
> </details>
> 
> 
> ## meta-balena-2.82.6
> ### (2021-07-15)
> 
> * dnsmasq: Restart when config.json changes [Kyle Harding]
> * balena-config-vars: Restart target when config.json changes [Kyle Harding]
> * balena-config-vars: Add config-json.target service [Kyle Harding]
> * balena-config-vars: Restore null as valid for dnsServers [Kyle Harding]
> 
> ## meta-balena-2.82.5
> ### (2021-07-15)
> 
> * kernel-headers-test: Update base image to buster [Florin Sarbu]
> 
> ## meta-balena-2.82.4
> ### (2021-07-14)
> 
> * tests: Add hup test suite [Robert Günzler]
> 
> ## meta-balena-2.82.3
> ### (2021-07-13)
> 
> * Check that the hostapp image fits the inactive partion on HUP [Alex Gonzalez]
> * image-balena: Add check for docker image size [Alex Gonzalez]
> * balena-image: Break down the rootfs image size calculation [Alex Gonzalez]
> * image_types_balena: Add rootfs size calculation function [Alex Gonzalez]
> 
</details>

# v2.82.2+rev2
## (2021-08-11)

* Add NFSD built-in module [Alex Gonzalez]

# v2.82.2+rev1
## (2021-07-13)


<details>
<summary> Update meta-balena from v2.80.5 to v2.82.2 [Alexandru Costache] </summary>

> ## meta-balena-2.82.2
> ### (2021-07-13)
> 
> * Update balena-supervisor from v12.8.8 to v12.9.3 [Miguel Casqueira]
> 
> ## meta-balena-2.82.1
> ### (2021-07-12)
> 
> * balena-hostname: add comments and improve logging [Mark Corbin]
> * meta-balena: rename resin-hostname to balena-hostname [Mark Corbin]
> 
> ## meta-balena-2.82.0
> ### (2021-07-10)
> 
> * networkmanager: Rename references to resin [Kyle Harding]
> * resin-proxy-config: Rename to balena-proxy-config [Kyle Harding]
> * resin-ntp-config: Rename to balena-ntp-config [Kyle Harding]
> * resin-net-config: Rename to balena-net-config [Kyle Harding]
> 
> ## meta-balena-2.81.1
> ### (2021-07-09)
> 
> * balena-engine: Restore previous systemd service settings [Kyle Harding]
> 
> ## meta-balena-2.81.0
> ### (2021-07-06)
> 
> * recipes-core: add a 'network connectivity wait' service [Mark Corbin]
> 
> ## meta-balena-2.80.12
> ### (2021-07-05)
> 
> * Remove CODEOWNERS [Michal Toman]
> 
> ## meta-balena-2.80.11
> ### (2021-07-01)
> 
> * get journal logs at the end of the suite [rcooke-warwick]
> 
> ## meta-balena-2.80.10
> ### (2021-06-24)
> 
> * hostapp-update-hooks: Migrate supervisor database [Kyle Harding]
> * hostapp-update-hooks: Revert sv database path used by previous hooks [Kyle Harding]
> 
> ## meta-balena-2.80.9
> ### (2021-06-21)
> 
> * balena-engine: refactor systemd service [Robert Günzler]
> 
> ## meta-balena-2.80.8
> ### (2021-06-21)
> 
> * Update balena-supervisor from v12.8.7 to v12.8.8 [Florin Sarbu]
> 
> ## meta-balena-2.80.7
> ### (2021-06-18)
> 
> * prevent failed teardown from making test hang [rcooke-warwick]
> 
> ## meta-balena-2.80.6
> ### (2021-06-17)
> 
> * catch error if image path is corrupted [rcooke-warwick]
> 
</details>

# v2.80.5+rev5
## (2021-07-12)

* balena-image: Install imx-boot in the boot partition [Alexandru Costache]

# v2.80.5+rev4
## (2021-07-09)

* balena-image: Install bootloader for flasher images [Alexandru Costache]

# v2.80.5+rev3
## (2021-07-09)

* iot-gate-imx8: Fix provisioning instructions [Alexandru Costache]

# v2.80.5+rev2
## (2021-07-07)

* Add balena-yocto-scripts upstream source [Alex Gonzalez]

# v2.80.5+rev1
## (2021-07-06)


<details>
<summary> Update meta-balena from v2.79.7 to v2.80.5 [Alexandru Costache] </summary>

> ## meta-balena-2.80.5
> ### (2021-06-17)
> 
> * update-balena-supervisor: Improve obtaining the supervisor directory name [Alexandru Costache]
> * Update balena-supervisor from v12.7.0 to v12.8.7 [Miguel Casqueira]
> 
> ## meta-balena-2.80.4
> ### (2021-06-14)
> 
> * kernel-headers-test: simplify example module Makefile [Joseph Kogut]
> 
> ## meta-balena-2.80.3
> ### (2021-06-10)
> 
> * Add oneshot service to migrate supervisor state config [Kyle Harding]
> 
> ## meta-balena-2.80.2
> ### (2021-06-09)
> 
> * update-balena-supervisor: Refactor script to ensure target version is ran [Alexandru Costache]
> 
> ## meta-balena-2.80.1
> ### (2021-06-07)
> 
> * bluez5: Disable PnP Device Information service [Zahari Petkov]
> 
> ## meta-balena-2.80.0
> ### (2021-06-07)
> 
> * Revert Go 1.16 recipes [Joseph Kogut]
> 
> ## meta-balena-2.79.10
> ### (2021-06-03)
> 
> * supervisor: Remove symlink to legacy resin sysconfig [Kyle Harding]
> * hostapp-update-hooks: Migrate resin-supervisor to balena-supervisor [Kyle Harding]
> * supervisor: Remove legacy resin supervisor container [Kyle Harding]
> 
> ## meta-balena-2.79.9
> ### (2021-06-03)
> 
> * hostapp-update-hooks: Sync to disk when hook is done [Alex Gonzalez]
> * extract-balena-ca: Sync changes to disk in case of power loss [Alex Gonzalez]
> * resin-net-config: Make sure to sync changes to disk in case of power loss [Alex Gonzalez]
> 
> ## meta-balena-2.79.8
> ### (2021-06-02)
> 
> * bluez: Set policy configuration to AutoEnable [Alex Gonzalez]
> * bluez5: Replace executable path directory in unit file [Alex Gonzalez]
> 
</details>

# v2.79.7+rev1
## (2021-06-02)


<details>
<summary> Update meta-balena from v2.75.0 to v2.79.7 [Mark Corbin] </summary>

> ## meta-balena-2.79.7
> ### (2021-05-26)
> 
> * meta-balena: rename connectivity packagegroup [Mark Corbin]
> 
> ## meta-balena-2.79.6
> ### (2021-05-26)
> 
> * bluez5: Use bluez5 recipe from poky master [Zahari Petkov]
> 
> ## meta-balena-2.79.5
> ### (2021-05-21)
> 
> * README: Update supported Yocto versions [Alex Gonzalez]
> 
> ## meta-balena-2.79.4
> ### (2021-05-21)
> 
> * Skip some services when running under docker [Robert Günzler]
> 
> ## meta-balena-2.79.3
> ### (2021-05-20)
> 
> * kernel-resin: disable panic on hung task [Joseph Kogut]
> 
> ## meta-balena-2.79.2
> ### (2021-05-19)
> 
> * Add boot-splash test to unmanaged suite [rcooke-warwick]
> 
> ## meta-balena-2.79.1
> ### (2021-05-18)
> 
> * balena-os: Add preferred provider for Go native [Alex Gonzalez]
> 
> ## meta-balena-2.79.0
> ### (2021-05-13)
> 
> * balena-engine: build in GOPATH mode [Joseph Kogut]
> * recipes-devtools: go: backport get_linuxloader [Joseph Kogut]
> * meta-resin-pyro: go-native: include fix-goarch.inc [Joseph Kogut]
> * meta-balena-common: upgrade from go 1.12.17 to 1.16.2 [Joseph Kogut]
> 
> ## meta-balena-2.78.2
> ### (2021-05-13)
> 
> * balena-config-vars: improve handling of NM config parameters [Mark Corbin]
> 
> ## meta-balena-2.78.1
> ### (2021-05-12)
> 
> * Add Device Tree tests [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-2.78.0
> ### (2021-05-10)
> 
> * Add symlinks and aliases for legacy resin namespaces [Kyle Harding]
> * Rename resin-supervisor to balena-supervisor [Kyle Harding]
> 
> ## meta-balena-2.77.2
> ### (2021-05-10)
> 
> 
> <details>
> <summary> Update balena-supservisor from v12.5.10 to v12.7.0 [Kyle Harding] </summary>
> 
>> ### balena-supervisor-12.7.0
>> #### (2021-05-07)
>> 
>> * Backwards compatility changes for old resin namespaces [Kyle Harding]
>> * Change container name to balena_supervisor [Kyle Harding]
>> * Rename resin-supervisor to balena-supervisor [Kyle Harding]
>> 
>> ### balena-supervisor-12.6.8
>> #### (2021-05-06)
>> 
>> * Show warning instead of exception for invalid network config [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.6.7
>> #### (2021-05-06)
>> 
>> * Patch awaiting response when checking if supervisor0 network exists [Miguel Casqueira]
>> 
>> ### balena-supervisor-12.6.6
>> #### (2021-05-06)
>> 
>> * Fix parsing driver_opts from compose to docker network creation [quentinGllmt]
>> 
>> ### balena-supervisor-12.6.5
>> #### (2021-05-06)
>> 
>> 
>> <details>
>> <summary> Update balena-register-device and send extra info at provision time [Pagan Gazzard] </summary>
>> 
>>> #### balena-register-device-7.2.0
>>> ##### (2021-04-29)
>>> 
>>> * Support `supervisorVersion`/`osVersion`/`osVariant`/`macAddress` fields [Pagan Gazzard]
>>> 
>>> #### balena-register-device-7.1.1
>>> ##### (2021-04-29)
>>> 
>>> * Update dependencies [Pagan Gazzard]
>>> 
>>> #### balena-register-device-7.1.0
>>> ##### (2020-07-13)
>>> 
>>> * Switch from randomstring to uuid for generating device uuids [Pagan Gazzard]
>>> 
>>> #### balena-register-device-7.0.1
>>> ##### (2020-07-13)
>>> 
>>> * Add .versionbot/CHANGELOG.yml for nested changelogs [Pagan Gazzard]
>>> 
>>> #### balena-register-device-7.0.0
>>> ##### (2020-07-06)
>>> 
>>> * Convert to type checked javascript [Pagan Gazzard]
>>> * Drop callback interface in favor of promise interface [Pagan Gazzard]
>>> * Switch to a named export [Pagan Gazzard]
>>> * Convert to typescript [Pagan Gazzard]
>>> * Update to typed-error 3.x [Pagan Gazzard]
>>> * Switch to returning native promises [Pagan Gazzard]
>>> * Update to balena-request 11.x [Pagan Gazzard]
>>> * Use typescript import helpers [Pagan Gazzard]
>>> 
>> </details>
>> 
>> 
>> ### balena-supervisor-12.6.4
>> #### (2021-05-05)
>> 
>> * Log error responses from API when reporting state [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.6.3
>> #### (2021-05-04)
>> 
>> * Added configurations.md to document all configurable vars [Miguel Casqueira]
>> 
>> ### balena-supervisor-12.6.2
>> #### (2021-04-30)
>> 
>> * Remove version tag from livepush generated image [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.6.1
>> #### (2021-04-27)
>> 
>> * Remove mz, mkdirp, body-parser dependencies [Christina Wang]
>> 
>> ### balena-supervisor-12.6.0
>> #### (2021-04-27)
>> 
>> * Bump dockerode types to 2.5.34 [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.5.16
>> #### (2021-04-27)
>> 
>> * Enable docker layer caching on CircleCI [Miguel Casqueira]
>> 
>> ### balena-supervisor-12.5.15
>> #### (2021-04-26)
>> 
>> * Added clean step to remove previous builds before running tests [Miguel Casqueira]
>> 
>> ### balena-supervisor-12.5.14
>> #### (2021-04-26)
>> 
>> * balena-supervisor: replace references to resin-vars [Mark Corbin]
>> 
>> ### balena-supervisor-12.5.13
>> #### (2021-04-25)
>> 
>> * Update supervisor to typescript 4 [Felipe Lalanne]
>> 
>> ### balena-supervisor-12.5.12
>> #### (2021-04-20)
>> 
>> * Bump ssri from 6.0.1 to 6.0.2 [dependabot[bot]]
>> 
>> ### balena-supervisor-12.5.11
>> #### (2021-04-14)
>> 
>> * Refactor extra_uEnv to not match with intel nuc [Miguel Casqueira]
>> 
> </details>
> 
> 
> ## meta-balena-2.77.1
> ### (2021-05-10)
> 
> * Update os-config from v1.2.0 to v1.2.1 [Kyle Harding]
> 
> ## meta-balena-2.77.0
> ### (2021-05-05)
> 
> * grub update hook: move variables from grub.cfg to grubenv [Michal Toman]
> 
> ## meta-balena-2.76.0
> ### (2021-04-30)
> 
> * kernel: Always include overlayfs support [Robert Günzler]
> 
> ## meta-balena-2.75.1
> ### (2021-04-29)
> 
> * grub: grub-efi: buildin gzio for gz compressed kernels [Joseph Kogut]
> 
</details>

* balena-iot-gate-imx8: rename connectivity packagegroup [Mark Corbin]

# v2.75.0+rev3
## (2021-05-14)

* Fix typo that prevented setting the preferred provider as u-boot-compulab-fw-utils for u-boot-fw-utils [Florin Sarbu]

# v2.75.0+rev2
## (2021-05-10)

* conf/layer: Remove vendor console resize scripts [Alexandru Costache]

# v2.75.0+rev1
## (2021-05-07)


<details>
<summary> Update meta-balena from v2.71.5 to v2.75.0 [Alexandru Costache] </summary>

> ## meta-balena-2.75.0
> ### (2021-04-22)
> 
> * Update mobynit to the new multi-container hostOS specification [Alex Gonzalez]
> 
> ## meta-balena-2.74.0
> ### (2021-04-20)
> 
> * balena-engine: Update to 19.03.18 [Robert Günzler]
> 
> ## meta-balena-2.73.15
> ### (2021-04-20)
> 
> * modemmanager:u-blox-switch: Rework the u-blox modem switch to ECM mode [Florin Sarbu]
> 
> ## meta-balena-2.73.14
> ### (2021-04-19)
> 
> * device-progress: do not force an exit code [Matthew McGinn]
> 
> ## meta-balena-2.73.13
> ### (2021-04-19)
> 
> * add retries to status check [rcooke-warwick]
> 
> ## meta-balena-2.73.12
> ### (2021-04-16)
> 
> * meta-balena: rename resin-vars to balena-config-vars [Mark Corbin]
> 
> ## meta-balena-2.73.11
> ### (2021-04-16)
> 
> * patch: Add strict bootcount count condition [Vipul Gupta (@vipulgupta2048)]
> * patch: Reactivate Persistent Logging test [Vipul Gupta (@vipulgupta2048)]
> 
> ## meta-balena-2.73.10
> ### (2021-04-14)
> 
> * repo.yml: Move balena-supervisor reference to balena-os [Alex Gonzalez]
> 
> ## meta-balena-2.73.9
> ### (2021-04-14)
> 
> * Update balena-supervisor from v12.5.6 to v12.5.10 [Christina Wang]
> 
> ## meta-balena-2.73.8
> ### (2021-04-13)
> 
> * resin-mounts/etc-fake-hwclock: add dependency on resin-state services [Mark Corbin]
> 
> ## meta-balena-2.73.7
> ### (2021-04-13)
> 
> * fix udev test indentation [rcooke-warwick]
> * Added comments for easier debugging [rcooke-warwick]
> * Fix old tests + add new tests based on testlodge [rcooke-warwick]
> 
> ## meta-balena-2.73.6
> ### (2021-04-12)
> 
> * Add automated test checking for udev/resin_update_state_probe warnings [Michal Toman]
> * udev: Silence warnings from resin_update_state_probe [Michal Toman]
> 
> ## meta-balena-2.73.5
> ### (2021-04-06)
> 
> * Update balena-supervisor from v12.4.6 to v12.5.6 [Christina Wang]
> 
> ## meta-balena-2.73.4
> ### (2021-03-20)
> 
> * Add to persistent logging defn [Andrew Nhem]
> 
> ## meta-balena-2.73.3
> ### (2021-03-19)
> 
> * wifi: remove listed example as it's discontinued [Tomás Migone]
> 
> ## meta-balena-2.73.2
> ### (2021-03-17)
> 
> * hostapp-update: convert absolute symlinks to relative [Joseph Kogut]
> 
> ## meta-balena-2.73.1
> ### (2021-03-16)
> 
> * Update balena-supervisor from v12.3.5 to v12.4.6 [Felipe Lalanne]
> 
> ## meta-balena-2.73.0
> ### (2021-03-15)
> 
> * image_types_balena: make rootfs labeling generic [Joseph Kogut]
> * image_types_balena: make agnostic to root fstype [Joseph Kogut]
> * mkfs-hostapp-native: make agnostic to fstype [Joseph Kogut]
> 
> ## meta-balena-2.72.2
> ### (2021-03-15)
> 
> * balena: dissolve healthcheck-image-load into healthcheck script [Robert Günzler]
> 
> ## meta-balena-2.72.1
> ### (2021-03-11)
> 
> * Fix disablement of userspace firmware loading requests [Pelle van Gils]
> 
> ## meta-balena-2.72.0
> ### (2021-03-10)
> 
> 
> <details>
> <summary> os-config: Update os-config from v1.1.4 to v1.2.0 [Kyle Harding] </summary>
> 
>> ### os-config-1.2.0
>> #### (2021-02-23)
>> 
>> * os-config: rename flasher flag path [Kyle Harding]
>> 
> </details>
> 
> * Rename resin image types to balena [Kyle Harding]
> 
> ## meta-balena-2.71.7
> ### (2021-03-08)
> 
> * Apply aufs patches if aufs is present in kernel config [Kyle Harding]
> 
> ## meta-balena-2.71.6
> ### (2021-03-05)
> 
> * grub-efi: build required modules into grub image [Joseph Kogut]
> 
</details>

# v2.71.5+rev6
## (2021-03-09)

* Set correct mmcblk device for hostappupdate [Vicentiu Galanopulo]

# v2.71.5+rev5
## (2021-03-09)

* Add flash_evk to boot partition [Vicentiu Galanopulo]

# v2.71.5+rev4
## (2021-03-09)

* Update RESIN_BOOT_PARTITION_FILES [Vicentiu Galanopulo]

# v2.71.5+rev3
## (2021-03-08)

* Add u-boot-script for u-boot re-writing [Vicentiu Galanopulo]

# v2.71.5+rev2
## (2021-03-07)

* Fix u-boot compile error that needed bison-native dependency [Florin Sarbu]

# v2.71.5+rev1
## (2021-03-05)

* Update balena-yocto-scripts to v1.10.3 [Vicentiu Galanopulo]

<details>
<summary> Update meta-balena from v2.71.4 to v2.71.5 [Vicentiu Galanopulo] </summary>

> ## meta-balena-2.71.5
> ### (2021-03-03)
> 
> * initrdscripts: always use by-uuid symlink looking for flasher rootfs [Michal Toman]
> 
</details>

# v2.71.4+rev2
## (2021-03-04)

* Add svg icon for iot-gate-imx8 [Vicentiu Galanopulo]

* Add needed versionist files [Vicentiu Galanopulo]
* Add iot-gate-imx8 repo soureces [Vicentiu Galanopulo]

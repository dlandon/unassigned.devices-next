# Changelog

The **Next** series continues development of the plugins by the original author and focuses on ongoing maintenance, reliability improvements, and compatibility with current Unraid releases.

Development of the plugins will continue with ongoing maintenance, reliability improvements, and enhancements.

## Unassigned Devices / Unassigned Devices Preclear

## 2026.12.29

## Unassigned Devices

- Restore settings compatibility with Unraid 7.4.2.
- Improve remote share automount handling during array startup and shutdown.
- Improve ZFS pool and dataset management, including duplicate pool name prevention.
- Improve ZFS read-only and compression property handling.
- Improve disk formatting reliability, safety, and filesystem-specific settings management.
- Improve encrypted disk handling and prevent device naming conflicts.
- Improve local disk mounting reliability, timeout handling, and error reporting.
- Improve settings validation, configuration handling, and user interface consistency.
- Improve diagnostics reliability, privacy protection, and troubleshooting documentation.
- Add a Default compression option for ZFS and Btrfs filesystems.
- Add support for using server inode numbers on SMB remote shares while preserving existing behavior by default.

## Unassigned Devices Preclear

- Improve disk clearing and stress testing reliability.
- Correct SMART monitoring and preclear report generation.
- Restore average speed reporting.
- Improve failure detection and completion notifications.
- Correct checksum handling.
- Improve script reliability and maintainability.
- Update preclear_disk.sh to version 2.0.06.

## Unassigned Devices / Unassigned Devices Preclear

## 2026.12.18

## Unassigned Devices

### Disk Management and Data Protection

- Prevent disconnected array and pool disks from being treated as unassigned devices when reconnected with a different device name, reducing the risk of accidental data loss.
- Validate disk eligibility, check command results, and verify UUID changes.
- Verify that encrypted disks can be unlocked and the filesystem UUID successfully changed before updating the LUKS UUID.
- Correct disk password selection when multiple encrypted devices are available.
- Display the password prompt when formatting encrypted NTFS disks.
- Correct ZFS pool upgrade detection, exclude features requiring manual activation, and verify upgrade results.
- Prevent upgrading ZFS pools that are unavailable, read-only, or subject to compatibility restrictions.

### SMB and NFS

- Preserve private NFS export rules when switching to Public or disabling NFS exports.
- Refresh cached remote NFS exports to remove obsolete paths, enforce case-sensitive matching, and prevent concurrent cache update conflicts.
- Require SMB encryption when enabled and prevent fallback to an unencrypted connection.
- Correct SMB security, user access, and Time Machine setting dependencies.
- Correct the SMB 1.0 mount warning.
- Correct the SMB case sensitivity setting label to accurately reflect Samba filename handling.
- Validate CIFS UID and GID settings and enforce the supported range of 1 through 65535.

### User Interface and Documentation

- Standardize Settings controls and disable unavailable options, empty device dropdowns, and their associated action buttons.
- Enable the Set Password button only when the disk password has changed.
- Prevent Remote Tests from running with invalid selections or overlapping tests.
- Update Help text throughout Unassigned Devices for clarity, consistency, and accuracy.
- Update Troubleshooting guidance and command-line documentation, including recommendations for device scripts and disk aliases.

## Unassigned Devices Preclear

### Disk Identification and Data Protection

- Prevent preclear from starting on a replacement disk when device assignments change after opening the Preclear dialog.
- Prevent stale disk information and SMART settings after hot-plugging disks, including devices with duplicate short serial numbers.
- Prevent incorrect session selection when disks have duplicate short serial numbers.
- Retry failed disk signature probes once and log detailed failure diagnostics.
- Recheck disk eligibility after a preclear session finishes.
- Recognize hashed preclear session names during disk discovery.

### Session Management

- Prevent failed preclear starts from leaving an incorrect starting status or overwriting an active session.
- Detect missing resume files and `tmux` startup failures and continue processing remaining selected disks.
- Correct an error when stopping a paused preclear session.
- Correctly report failed resume operations and refresh disk status after each resume attempt.
- Restrict pause and resume operations to active preclear sessions and prevent stale session directories from being processed.
- Verify pause and resume operations, log failures, and accurately report operation results.
- Improve Fix Preclear recovery while preserving saved sessions, reports, settings, and logs.

### Queue Management

- Prevent the queue manager from exiting when all preclear sessions are paused for more than 60 seconds, preserving queue limits when sessions resume.
- Correct the queue configuration path so queue limit changes take effect while preclear sessions are running.
- Improve queue manager startup, shutdown, stale PID handling, and error reporting.
- Validate queue limits and verify that the queue manager applies the requested setting.

### User Interface and Documentation

- Correct opening the Preclear dialog for a specified disk.
- Improve toolbar organization and clarify the Start Preclear on Multiple Disks operation.
- Disable the Start button when no disks are selected for multiple-disk preclear.
- Refactor Help text and dialog descriptions to clarify disk operations, data loss warnings, verification options, queue management, session controls, and troubleshooting.

## Unassigned Devices - Next / Unassigned Devices Plus - Next

## 2026.12.13

## Unassigned Devices - Next

### Fixes and Improvements

- Skip NFS exports for NFS, CIFS, and exFAT mounts. Log the mount path and filesystem type when an export is skipped.
- Prevent duplicate NFS exports and remove stale UD export entries.
- Log exportfs reload diagnostics to simplify troubleshooting NFS export failures.

## Unassigned Devices Plus - Next

### Fixes and Improvements

- Update exfatprogs.

## Unassigned Devices - Next / Unassigned Devices Preclear - Next

## 2026.11.28

## Unassigned Devices - Next

### Fixes and Improvements

- Use defaults quietly when the runtime configuration cannot be read, and block saves after a failed parse to protect the existing configuration.
- Hold the INI lock throughout configuration updates for disks, remote shares, and ISOs. Report save failures and retain device scripts if configuration removal fails.
- Save the encryption key and IV together. Preserve the stored disk password if encryption fails, and keep plaintext passwords and temporary settings out of the flash copy.
- Correct assigned-disk detection. Block formatting and partition removal if Unraid’s disk list cannot be read, and reject unsupported filesystems before modifying the partition table.
- Verify disk label changes before saving a new mount point, check the sanitized name for duplicates, and close the LUKS mapper if mounting fails.
- Parse mount-table entries correctly when device paths or mount points contain commas or escaped characters.
- Lock NFS export updates, remove only exact mount-point matches from both exports files, and report read, write, and reload failures.
- Fix a longstanding issue where remote CIFS mounts were exported over NFS, causing export reload errors. SMB sharing remains available.
- Export read-only mounts as read-only SMB shares so Windows reports an access error on attempted deletion. Enable the Recycle Bin only for writable local mounts.
- Prevent overlapping hotplug workers from processing the same request. Handle stale request markers and report queue and wait failures.
- Refresh Btrfs pool membership on a cache miss and prevent spin-status cleanup from overwriting concurrent disk updates.
- Preserve existing cache files if JSON encoding or a temporary file write fails.
- Use the configured default when the free-space display setting is missing, and handle an unset Time Machine size limit without a warning.
- Remove unused helpers, variables, and redundant assignments.

## Unassigned Devices Preclear - Next

## 2026.11.24

### Fixes and Improvements
- Refresh disk discovery when the Preclear page opens and use cached disk information for routine footer status updates.
- Improve contrast for status text and action icons in the Preclear footer tooltip in both light and dark themes.
- Update Preclear help to match the current Enhanced operation menu.
- Add a Read Disk operation to the Enhanced script. It reads the entire disk and reports read errors without writing to the disk or verifying its preclear signature or data contents.

## Unassigned Devices - Next / Unassigned Devices Preclear - Next

## 2026.11.09

## Unassigned Devices - Next
### Fixes and Improvements
- Improve installation reliability and preserve the current plugin bundle during cleanup.
- Prevent removal while preclear jobs are active or devices cannot be unmounted, while allowing removal when only completed sessions remain.
- Improve uninstall cleanup and restore the original Dynamix page only when a saved copy exists.
- Clear stale reboot-required status after successful mountpoint setup.
- Recognize precleared disks with visible marker partitions and consistently offer Format and Preclear.
- Validate SMB credentials and share access before saving remote shares, with clearer messages and failure logging.
- Report conflicting unmount requests as failures.
- Protect disk spin status updates from concurrent changes.
- Handle incomplete partition information during hot-plug discovery without PHP warnings.
- Use explicit device arguments when processing nested mount and unmount requests.

## Unassigned Devices Preclear - Next
### Fixes and Improvements
- Install the appropriate tmux and utempter packages for each Unraid version.
- Preserve existing root tmux configuration and clear stale unsupported status after successful validation.
- Recognize and verify precleared disks with visible marker partitions, including disks larger than 2 TB.
- Preserve the current plugin bundle during cleanup.
- Avoid unnecessary disk probing so idle disks can remain spun down, while discovering sleeping candidates during installation.
- Allow plugin removal when only completed preclear sessions remain, while continuing to protect active jobs.
- Start fresh disk writes at byte zero to prevent leftover partition metadata.
- Remove temporary resume files after completion to prevent unnecessary Resume prompts.

## Unassigned Devices - Next / Unassigned Devices Preclear - Next / Unassigned Devices Plus - Next

## 2026.11.01

## Unassigned Devices - Next
### Fixes
- Corrected mount-button status for disks with partitions but no filesystem.
- Show -- when no filesystem is detected, including on ZFS volumes.
- Improved reporting of filesystem detection mismatches with udev.
- Associated preclear status indicators with the correct device when short serial numbers are duplicated.
- Recognized verified preclear marker partitions, offering Format and Preclear consistently.
- Removed both hash-keyed and legacy preclear resume files when formatting a disk.
- Stopped installation and reported bundle extraction failures.
- Prevented removal while preclear sessions are active or devices cannot be unmounted.
- Cleared stale reboot-required status after successful mountpoint setup.
- Improved uninstall cleanup of utility symlinks and restoration of the original Dynamix page.

## Unassigned Devices Preclear - Next
### Fixes
- Identified disks by device path in queue and multi-disk actions.
- Used a hash of the full disk serial for tmux sessions and resume files, retaining support for legacy sessions and resume files.
- Matched individual-drive log links to the serial used in the preclear log.
- Saved and displayed completed reports using the unique disk key, retaining support for legacy reports.
- Recognized verified preclear markers exposed by Linux as partitions, including on disks larger than 2 TB.
- Clarified that Resume All applies to paused sessions.
- Stopped installation and reported bundle extraction failures.
- Prevented removal while preclear sessions are active, paused, or queued.
- Installed only the tmux and utempter packages appropriate for the Unraid version.
- Cleared stale unsupported status after a successful tmux check.
- Preserved existing root tmux configuration during installation.

## Package Updates
- Updated tmux and utempter packages.
- Updated the enhanced preclear script to version 2.0.03.

## Unassigned Devices Plus - Next
### Updates and Fixes
- Updated exfatprogs, libbsd, libmd, and parted packages.
- Corrected the legacy plugin conflict message.
- Reported missing exFAT utilities while continuing to link the remaining available tools.

## Unassigned Devices - Next / Unassigned Devices Preclear - Next

## 2026.10.25

### Fixed
- Made minor UI fixes to the Unassigned Devices page and dashboard tile.
- Improved robustness on the Unassigned Devices main page.
- Fixed the **Done** text on the file system check dialog in Unraid 7.4.0-rc.1.
- Relaxed the format validity check, which was too restrictive.
- Fixed Device Settings so clearing the user file field removes the device association without deleting the file from the flash drive.
- Paused dashboard tile refreshes while the SMART menu is open, preventing it from closing unexpectedly.
- Fixed the dashboard tile to respect the selected display mode: text, colored bar, or gray bar.
- Fixed switch behavior on the UD main page and in Device Settings so displayed states stay synchronized with their settings. Historical visibility is now independent of the Disks switch.
- Refactored the mount/unmount button handler.

### Added
- Delete the preclear resume file after a disk is successfully formatted, preventing an inappropriate preclear resume.
- Added a dashboard tile settings link to the Unassigned Devices Settings page.
- Prevented long identifiers from overflowing confirmation dialogs by displaying them with a middle ellipsis.
- Added disk serial numbers to the **Clear Disk** and **Remove Partition** dialogs. The full serial is available on hover.

### Fixed
- Fixed the missing **Done** button in the preclear log and refactored the code for improved robustness.
- Before a write operation, verify that the disk has no file systems. Non-write verification operations, such as **Verify Signature**, are not subject to this check.


## Unassigned Devices - Next / Unassigned Devices Preclear - Next

## 2026.10.15

### Formatting & Disk Safety
- Strengthened Format validation to block formatting when disk information cannot be verified or the disk is in use.
- Improved recognition of verified empty partition tables and preclear signatures when determining whether formatting is allowed.
- Formatting now stops if partition creation or filesystem preparation fails.
- Reduced repeated GPT partitioning commands to shorten formatting time.

### Partition & Disk Clearing
- Strengthened partition removal and disk clearing safeguards to protect mounted, assigned, and busy disks.
- Partition removal and disk clearing now detect command failures and report unsuccessful operations.
- Disk clearing removes recognized signatures from all discovered partitions and the disk.
- The Clearing status now covers validation and is removed when the operation completes or fails.

### Mounting & Configuration
- Disk and remote-share logs now identify the operation preventing a mount or unmount.
- Corrected disk-name validation so a blank name restores the default devX name without allowing reserved device designations as aliases.

### Dashboard
- Added a JSON data action that provides the dashboard tile with device details and partition statistics.
- Added an Unassigned Devices dashboard tile showing device names, icons, status, temperature, SMART health, and utilization. It includes historical disks in standby and refreshes every three seconds while visible.

### Preclear Safety & Eligibility
- Strengthened preclear eligibility checks to exclude assigned, formatted, mounted, or busy disks.
- Improved consistency between UD and the Preclear UI when offering preclear operations.
- Added clearer logging when preclear cannot start or a disk fails eligibility checks.

### Job Discovery & Resume
- Improved disk discovery so running jobs remain visible and saved jobs appear resumable only when the disk identity is verified.
- Added disk identity verification before resuming a saved preclear job.
- Tightened process detection to identify the specific disk being processed.

### Command-Line Cleanup
- Removed the obsolete, unused dialog-based preclear.sh command-line interface.

## Unassigned Devices - Next

## 2026.10.12

### Disk Detection & Safety
- Improved detection of missing or conflicting partition and filesystem information. Formatting is blocked when disk information cannot be verified.
- Corrected USB disk detection to preserve USB automount and sharing behavior.

### Configuration & Help
- Preserved saved USB disk settings when device identifiers change on Unraid 7.3.3 and 7.4.0-rc1.
- Updated Udev help text to explain device detection issues and how to refresh device information.

### USB Disk Identifier Changes
- On Unraid 7.3.3 and 7.4.0-rc1, Udev may report both the USB enclosure ID (`ID_USB_SERIAL`) and the drive's own ID (`ID_SERIAL`). UD keeps using the older USB ID when a matching configuration entry exists, preserving the disk's saved settings. If that configuration is removed, UD has no old ID to match and uses the drive's own ID instead. The disk may then appear under a different ID with a new configuration entry. This is expected and allows drives in the same enclosure to be identified separately.

## Unassigned Devices - Next

## 2026.10.09

### NVMe Detection & Compatibility
- Fixed NVMe disks incorrectly appearing empty with only the **Format** option on Unraid 7.3.3 and 7.4.0-rc1.
- Improved disk and partition identification across supported device types.

## Unassigned Devices - Next

## 2026.10.05

### Tailscale Discovery
- SMB and NFS server searches now include reachable Tailscale peers, using DNS names when available or IP addresses otherwise. Local servers appear first, with duplicates removed. NFS discovery still requires `showmount` exports.

### Remote Share Reliability
- Improved duplicate detection prevents the same share from being mounted through different Tailscale names or IP addresses while allowing existing configurations to be updated.
- Corrected NFS mount-status detection when the reported server name differs from the configured name, and fixed duplicate mountpoint checking across devices.

## Unassigned Devices - Next

## 2026.09.17

### Changes
- Fixed IPv6 handling for NFS and CIFS remote share mounts, including mounted-status detection.
- Fixed **Load Shares** when the remote server uses an IPv6 address.
- Improved overall IPv6 remote share handling.
- Removed the unnecessary `sync` command when removing all partitions. This prevents potentially long delays when the array has heavy file activity.
- Added the Unraid version to UD Diagnostics.

## Unassigned Devices - Next / Unassigned Devices Preclear - Next

## 2026.07.25

### Improvements
- Improved remote share status logging with clearer messages indicating when remote shares go online or offline.
- Improved plugin installation and uninstallation for a more reliable upgrade experience.
- Added additional safeguards to protect the unassigned.devices.cfg configuration file from corruption before it is written to the USB flash device.
- When Internal Boot is enabled, the Unraid flash device is no longer shown as an Unassigned Device since it cannot be managed by Unassigned Devices.

### Fixes
- Fixed several installation and uninstall issues.
- Fixed a potential configuration corruption issue under rare circumstances.

## Unassigned Devices - Next

## 2026.07.01

### Reliability & Device Management
- This release focuses on improving device handling, automation, and overall reliability. Numerous refinements were made to hotplug, detach, standby, ownership, and device script execution to make device management more predictable, especially in automated workflows.

### Automation & Scripting
- Device scripts have been significantly enhanced with isolated per-execution environments, preventing variable leakage between concurrent scripts while maintaining existing execution safeguards. New automation support also makes it easier to perform temporary hotplug operations that automatically clean up by unmounting devices when processing is complete.

### Diagnostics & Troubleshooting
- Diagnostics have been expanded with additional CIFS logging for remote share troubleshooting and log viewing for Historical Devices, making it easier to investigate detach, removal, and remote connectivity issues.

### Compatibility
- A small compatibility change removes the unused `LUKS` environment variable from the device script. Users with custom scripts referencing this variable should update those scripts accordingly.

## Unassigned Devices Plus - Next

### Maintenance
- This release updates several bundled system packages to their latest supported versions, providing ongoing compatibility, stability, and maintenance improvements.

## Unassigned Devices Preclear - Next

### Performance & Stability
- This release improves Preclear performance and reliability through internal refactoring and more efficient status handling. Signature verification has been strengthened, startup/shutdown edge cases have been resolved, and preclear operations now run with lower CPU and I/O priority to minimize impact on normal system workloads. The bundled `tmux` package has also been updated.

## Unassigned Devices - Next / Unassigned Devices Preclear - Next

## 2026.06.22

### Reliability & Stability
- Improved overall reliability of device management, hotplug handling, and background processing.
- Fixed several edge cases that could lead to stale device information or inconsistent status reporting.
- Improved synchronization between Unassigned Devices and Unassigned Devices Preclear during device events.
- Enhanced validation and execution checks to improve operational reliability.

### Performance & Efficiency
- Reduced unnecessary file operations and locking activity during configuration updates.
- Optimized disk status processing to reduce overhead and improve responsiveness.
- Streamlined internal status monitoring and update handling.

### Device & Share Management
- Improved handling of device information updates during hotplug events.
- Restored proper synchronization of Unassigned Devices shares when Unraid share services are refreshed.
- Improved overall consistency of device and share state management.

### Maintenance
- Corrected several PHP issues that could occur during array start and stop operations.
- Refactored portions of the disk status and validation logic for improved maintainability and long-term reliability.
- Improved validation routines used by Unassigned Devices Preclear.

## Unassigned Devices - Next

## 2026.06.19

### Reliability & Stability
- Improved overall mount, unmount, and device management reliability through significant internal refactoring.
- Added additional safeguards to prevent devices from entering invalid or improperly unmounted states.
- Improved shutdown handling to ensure devices and remote shares are cleanly unmounted and to reduce the chance of shutdown delays or hangs.
- Enhanced file locking and state management for more reliable configuration and status updates.

### Device Management
- Fixed several issues involving device removal, historical device handling, disk renaming, UUID changes, and mount point management.
- Added validation to ensure mount points are safe before mounting devices, helping prevent accidental data writes to incorrect locations.
- Improved handling of hotplug, formatting, and device-clearing events to keep device information synchronized and up to date.
- Fixed a long-standing issue where newly formatted NVMe partitions were not immediately recognized.

### Scripts & Automation
- Reworked device script execution, monitoring, logging, and abort handling for improved reliability.
- Added verification that scripts properly stop when aborted by the user or during system shutdown.
- Removed the legacy background script execution setting and simplified script behavior.
- Improved script logging and cleanup throughout the user interface.

### Performance & Responsiveness
- Improved UI refresh timing and responsiveness.
- Optimized hotplug processing by moving device assignment updates to background operations when appropriate.
- Reduced shutdown time by processing disk and remote share unmount operations in parallel.

### User Experience
- Improved warnings and messaging for device removal operations.
- Added additional logging and status reporting to help identify mount, unmount, and device-management issues.
- Cleaned up several dialogs and configuration workflows for a more consistent experience.

### Notes
- User Script abort operations involving rsync are limited by the way rsync spawns child processes. A pull request has been submitted to User Scripts to improve handling of these scenarios.

## 2026.05.26

### Improvements
- Updated encrypted disk handling to consistently use the built-in open and close operations
- Improved ZFS validation when formatting and mounting ZFS disks
- Updated help text and operation guidance for current functionality

### Fixes
- Extended VFAT sync timeout to improve reliability when unmounting devices outside of server shutdown
- Fixed encrypted disks failing to open during file system checks
- Fixed ntfs3 driver enablement on NTFS-formatted zvol devices
- Added validation to prevent use of reserved ZFS pool names

## 2026.05.10

### Fixes
- Fixed PHP warnings related to `htmlspecialchars()` on the main page

## 2026.04.22

### Stability and Reliability Improvements
- Improved script detection and termination for more accurate tracking and cleanup on UD devices.
- Fixed NTFS3 driver usage for encrypted NTFS disks and improved BTRFS usage reporting.
- Internal refactoring enhances reliability, reduces edge-case issues, and improves maintainability.

## 2026.04.06

### Major Improvements
- Improved overall reliability and stability of script execution, device monitoring, and runtime behavior  
- Enhanced locking mechanisms to prevent concurrency issues and potential deadlocks  
- Optimized page refresh behavior to reduce unnecessary activity and improve responsiveness  

### Remote Share Improvements
- Improved handling and reliability of remote share script execution  

### Filesystem and Device Enhancements
- Resolved issues with device statistics collection that could lead to stalled updates  
- Improved coordination of background processes to ensure proper execution order  

### User Interface Improvements
- Improved page refresh timing for better responsiveness and reduced system load  
- Prevented unnecessary device polling when the UI is not active  

### Diagnostics and Troubleshooting
- Improved error handling through proper return code propagation in command execution  
- Added safeguards such as timeouts to prevent indefinite hangs during background operations  

### Notes
- Improved compatibility with newer Unraid versions, including 7.3  
- Detailed technical changes are documented in the GitHub release notes

## 2026.03.27

Initial release of the **Next** series maintained by the original author.

The focus of this release is reliability, stability, and improved operational behavior...

Additional work has been done to reduce unnecessary polling and page refresh activity, UI changes to support Unraid 7.x Responsive Design, improve error handling, and add improved diagnostics and troubleshooting tools to assist with identifying configuration and mount issues.

### Major Improvements
- Significant reliability and stability improvements across device management, mounting, and monitoring
- Refactored device state handling and file locking for improved robustness
- Reduced unnecessary polling and UI refresh activity for better performance
- Improved handling of hotplug devices and device detection

### Remote Share Improvements
- Improved reliability of SMB and NFS remote share mounting
- Updated CIFS mount parameters to improve compatibility and prevent mount errors
- Added IPv6 support for SMB remote shares
- Improved diagnostics and testing tools for remote server connectivity

### Filesystem and Device Enhancements
- Improved support for encrypted disks and LUKS configuration options
- Improved handling of ZFS, Btrfs, ext4, and NTFS formatting and mounting
- Improved disk space calculations and mount status handling
- Added support for formatting disks compatible with the Unraid array

### User Interface Improvements
- Updated UI for compatibility with Unraid 7.x responsive design
- Reworked several settings pages for improved usability and clarity
- Improved tooltip behavior and UI layout consistency

### Diagnostics and Troubleshooting
- Added troubleshooting tools and diagnostics to assist with identifying configuration and mount issues
- Improved logging and debugging controls to reduce unnecessary log noise
- Added improved status reporting for device operations and preclear activity

### Notes
- Minimum supported Unraid version is now **6.12**
- This release resumes active development of the plugin
- Detailed technical changes are documented in the GitHub release notes

## Unassigned Devices Plus - Next

## 2026.03.27

Initial release of the **Next** series maintained by the original author.

### Fixes
- Updated filesystem tooling for compatibility with newer Unraid versions
- Replaced `exfat-utils` and `fuse-exfat` packages with `exfatprogs` when running Unraid 7.2
- Adjusted exFAT support for compatibility with Unraid 6.12 and 7.x
- Prevent removal of the `parted` package, which is now included and required by Unraid 7

### Notes
- Minimum supported Unraid version is now **6.12**
- This release resumes active development of the plugin
- Detailed technical changes are documented in the GitHub release notes

## Unassigned Devices Preclear - Next

## 2026.03.27

Initial release of the **Next** series maintained by the original author.

The focus of this release is reliability, stability, and improved operational behavior...

Additional work has been done for preclear robustness and UI changes to support Unraid 7.x Responsive Design.

### Improvements
- Refactored disk read/write routines for improved speed, reliability, and maintainability
- Improved pause and resume handling during preclear operations
- Added additional disk safety checks during preclear operations

### Enhancements
- Added periodic SMART monitoring during write operations to detect disk failures early
- Ensured all disk operations terminate immediately if a disk failure is detected
- Updated UI layout and dialog styling (Black Theme) for compatibility with recent Unraid UI changes
- Updated package handling and plugin structure

### Fixes
- Corrected several UI layout issues and tooltip behavior
- Fixed preclear icon visibility in Unassigned Devices page
- Corrected typo in preclear script

### Notes
- Minimum supported Unraid version is now **6.12**
- This release resumes active development of the plugin
- Detailed technical changes are documented in the GitHub release notes

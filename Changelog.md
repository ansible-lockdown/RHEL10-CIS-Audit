# Changes to RHEL10-CIS-Audit

## CIS Benchmark 1.0.1
## December 2026 - QA fixes

- 1.6.4: effective ssh cipher value checked, global policy form included
- 1.6.1: applied crypto policy checked against the configured policy
- 1.5.7, 1.5.8: weak sysctl conf values fail
- 2.1.20: skipped, not omitted, when an X server or desktop is required
- 6.3.1.3: last audit_backlog_limit on each boot entry checked
- 6.3.3.3: sudo log path from rhel10cis_sudolog_location
- 1.1.2.1.2 - 1.1.2.1.4: skipped when /tmp is not mounted
- 1.8.2 - 1.8.4: dconf lock patterns anchored
- 5.2.7: sugroup members from rhel10cis_sugroup_members (addresses https://github.com/ansible-lockdown/RHEL10-CIS/issues/137) - Thank you @skullbringer
- 5.3.2.1.3: root_unlock_time of 60 or more accepted, below 60 fails
- 5.4.1.1, 5.4.1.3: benchmark limits checked, not the role value
- 7.1.12: subuid and subgid ranges excluded - Thank you @skullbringer
- 7.1.12: subuid and subgid exclusions applied to the owner and group tests separately
- 1.4.1, 1.4.2: grub file modes stricter than 0600 accepted
- 1.1.1.3: hfs blacklist checked with modprobe --showconfig
- 1.1.1.6: overlay module name
- 1.1.2.x: fstab option tests ignore commented lines
- 1.5.7 - 1.5.10: sysctl and coredump patterns anchored
- 1.6.2: SHA1 matched anywhere in hash and sign
- 2.1.20: xorg-x11-server-Xwayland checked, skipped when desktop_required
- 3.1.1: kernel method checked on every boot entry with grubby
- 3.1.2: wireless driver modules checked
- 5.1.7: ClientAliveInterval and ClientAliveCountMax greater than 0
- 6.1.2: AIDE cron line regex, tests gated on cron or timer mode
- 6.2.1.2: file modes compared as octal, REVIEW negative matches
- 6.2.3.5: rsyslog patterns anchored
- 6.3.1.3: audit_backlog_limit checked on every boot entry
- 6.3.2.2 - 6.3.2.4: auditd.conf settings anchored
- 6.3.3.x: rules file checks work with one or many rules files
- 6.3.3.x: auid!= alternation fixed
- 6.3.3.x: interactive UID read from min_int_uid
- 6.3.3.20, 6.3.3.34: running rules accept auid!=unset
- 6.3.3.35, 6.3.3.36: benchmark checks for -c and -e 2
- 6.3.4.1 - 6.3.4.7: every audit log and config file checked
- 6.3.4.4: log_group read from auditd.conf
- 6.3.4.8 - 6.3.4.10: one file test per audit tool
- 7.2.2: shadow checked with a file test
- vars: sshd_allowusers empty, journald keepfree 500M and 50M

## November 2026 - QA fixes

- run_audit.sh minimum syver 0.16.0
- README requires syver 0.16.0
- company name MindPoint Group - A Quantum Sky Company
- 5.1.2: private host keys checked for owner, group root or ssh_keys and mode
- 5.1.3: public host key owner checked on its own
- 5.4.1.1, 5.4.1.2, 5.4.1.3: existing users checked per account
- 5.4.1.1, 5.4.1.2: existing user checks skipped unless rhel10cis_force_user_maxdays or rhel10cis_force_user_mindays
- 6.2.x: journald and rsyslog tests follow rhel10cis_journald_config and rhel10cis_rsyslog_config
- 6.2.3.3: effective ForwardToSyslog value checked
- 6.2.3.8: logrotate.conf rotate setting checked
- 3.3.1.1: level 2 gate
- run_audit.sh: OS name and version fall back when /etc/os-release is missing
- 1.6.4, 1.7.1, 1.7.3: inverse regexes closed
- 7.2.8: home directory tests limited to local interactive users
- 2.1.18: nginx-plus package checked
- 1.4.2: every file in /boot/grub2 checked, user.cfg not required
- 5.1.5: sshd_config.d Banner none check reads the files
- 2.1.21: runs on non mail servers, postfix inet_interfaces checked with postconf
- 5.1.x: sshd -T checks case insensitive
- 5.4.2.1, 5.4.2.2, 5.4.2.3: fail on any extra UID or GID 0 entry
- 5.4.1.5: INACTIVE anchored, existing users checked
- 5.4.1.6: password change dates compared as epoch seconds
- 5.4.2.5: root PATH checks for empty, current and unsafe directories
- 5.4.3.1: commented nologin lines ignored
- 5.3.2.1.2: unlock_time 0 or 900 and above
- 5.1.15: hmac-sha1-etm@openssh.com in the weak MAC list
- 1.2.1.3: skipped when the role does not set repo_gpgcheck
- 5.2.2: !use_pty in sudoers files fails
- 5.2.6: timestamp_timeout 0 to 15 accepted
- 5.3.2.3.3: skipped unless rhel10cis_disruption_high
- 5.4.1.5: existing user check limited to interactive users
- 6.2.2.1.1 - 6.2.2.1.4, 6.2.3.7: skipped on log servers
- rhel10cis_xinetd_server and rhel10cis_xinetd_mask removed
- 5.3.1.1 - 5.3.1.4: skipped unless rhel10cis_disruption_high and rhel10cis_allow_authselect_updates
- 5.3.1.5: pam_unix checked per stack type
- 5.3.2.3.1 pam files, 5.3.2.4.x, 5.4.2.1, 5.4.2.2, 5.4.2.7, 5.4.2.8: skipped unless rhel10cis_disruption_high
- 5.4.1.1: existing users skipped unless rhel10cis_disruption_high
- 7.2.9: dot file mode and owner checked, skipped unless rhel10cis_disruption_high and rhel10cis_dotperm_ansiblemanaged
- 5.1.18: MaxSessions above 10 fails
- 5.3.2.2.1, 5.3.2.2.2, 5.3.2.3.1: difok, minlen and remember accept any compliant value
- 5.4.2.6: root umask checked in effect and in the files
- 5.4.3.2: shell timeout checks ported from RHEL9-CIS-Audit
- 5.4.3.3: weak umask in any file fails
- 5.4.2.2: system account names matched exactly
- 5.4.2.7: UID_MIN, nobody and rhel10cis_system_users_shell used
- 5.2.4: rhel10cis_sudoers_exclude_nopasswd_list users excluded
- 5.2.5: grep pattern without stray escape
- 1.2.1.3: repo files checked for repo_gpgcheck disabled
- 5.1.16: MaxAuthTries value anchored
- 7.1.11, 7.1.12, 7.1.13: mount points read with findmnt
- 7.1.13: unowned or modified SUID and SGID files reported
- 1.1.2.1.2 - 1.1.2.1.4: options read from fstab or tmp.mount
- 1.1.2.3.x - 1.1.2.7.x: mount option tests skipped when the partition is not separate
- 5.1.4 - 5.1.22: sshd config file read from rhel10cis_sshd_config_file
- vars: rhel10_cis_sshd_config_file renamed to rhel10cis_sshd_config_file

## October 2026 - QA fixes

- 2.2.3, 2.2.4: workstation meta set to level 1
- 5.3.2.1.3: level 2 gate no longer also requires level 1
- 6.2.1.4: rsyslog tests no longer render without the service parent
- 6.2.1.4: rsyslog no longer requires systemd-journald stopped (addresses RHEL10-CIS #114) - Thank you @rajsshah86
- 6.2.4.1: rhel10cis_logfile_perms_exclude files skipped (addresses RHEL10-CIS #91) - Thank you @skullbringer
- 7.2.5: level 1 gate added
- 1.7.2: banner trimmed before comparison
- 1.7.2: unterminated Linux regex closed
- 3.1.1: IPv6 disable tests skipped when IPv6 is required
- run_audit.sh uses syver v0.13.0 by default
- README describes syver

## August 2026 - QA pass: goss correctness fixes

- Fixed 1.8.1 banner regex that made the whole gossfile fail to load on desktop hosts
- Renamed the 1.8.5 lock key that collided with 1.8.4 and silently dropped one check
- Fixed 5.1.16 and 5.3.2.3.3 structures so their checks actually run
- Corrected wrong package names in 2.1.4, 2.1.7, 2.1.8, 2.1.16 and 2.1.19 that always passed
- Added sort before uniq -d in 7.2.4-7.2.7 so non-adjacent duplicates are detected
- Fixed neighbour-toggle gates in 3.3.1.6, 3.3.2.4 and 7.1.6
- Corrected 1.8.4/1.8.5 paths and bodies, 6.2.3.6 gate polarity and several broken regexes
- Aligned vars/CIS.yml values with the remediation defaults and removed a site-specific profile name
- Fixed 1.5.1 exec and stdout that never matched a valid `* hard core 0` entry thanks to @rajsshah86 public issue #15
- Allowed a locked root account (L) as well as a set password (P) in 5.4.2.4 thanks to @rajsshah86 public issue #16
- Accepted 3-digit and more restrictive root umask values in 5.4.2.6 thanks to @rajsshah86 public issue #17
- Corrected the 6.3.3.8 live check to expect dir= for the NetworkManager directory thanks to @rajsshah86 public issue #18
- README updates and updated contributing and contributors

## July 2026
- Updated links that the audit comes from goss-org moved to krameff

## June 2026 - QA pass: orphaned toggle cleanup

- Removed `rhel10cis_rule_5_3_2_2_8` from `vars/CIS.yml`
- 6.2.2.2 updated for journald

## April 2026 - QA Updates

- goss.yml: added missing journald conditional guard for section_6/cis_6.2.2.x
- 6.2.1.4: fixed duplicate/typo key names (not ryslog_system -> not_rsyslog_system / not_journald_system)
- 2.1.21: fixed missing pipe separator in title and inconsistent wording (agent -> agents)
- 2.4.2.1: fixed missing space before pipe separator in title
- 6.2.3.7, 6.2.3.8: removed blank line before YAML document marker
- vars/CIS.yml: removed orphan variable rhel10cis_rule_5_3_2_2_8
- Added missing NIST800-53R5 mappings to 1.1.1.1, 1.5.10, 1.8.6, 2.3.3, 6.1.3, 6.3.3.3
- Normalized CIS_ID format in section_1/cis_1.1.1.x from inline to list format

## March 2026 - audit alignment

- title alignment for CIS documentation
- yml file start added
- meta data fixes

## CIS 1.0.1

2026 FEB QA UPDATES

- removed 5.3.2.x from vars/main
- updated BENCHMARK_VER to 1.0.1 in run_audit.sh
- updated LICENSE copyright year to 2026
- standalone.yml: fixed section_1/cis_1.8 path to cis_1.8.x
- standalone.yml: fixed section_3/cis_3.3 path to cis_3.3.1 and cis_3.3.2
- standalone.yml: added missing section_6 paths (6.2.1.x, 6.2.2.1.x)
- standalone.yml: fixed section_6/cis_6.2.4 path to cis_6.2.4.x
- README.md: fixed "clone" to "cloned", "RHEL 9" to "RHEL 10", heading capitalization
- vars/CIS.yml: fixed typos (",a llow" and "seperated")
- Changelog.md: fixed typos (udpated, npt, seperate)
- 1.1.2.5.1: fixed NIST800-53R4 to NIST800-53R5
- 1.4.2: fixed missing space in title pipe separator
- 1.5.4: fixed swapped live/conf test descriptions
- 3.3.1.4: fixed missing space in title pipe separator
- 5.1.2: fixed malformed _group/_user title suffixes to pipe-separated format
- 5.1.3: fixed malformed _group/_user title suffixes and variable typo (keysperm to keyperms)
- 5.2.1: fixed template variable spacing and indentation

- 3.1.1
  - Added option to audit disable IPv6 via sysctl (original method) or via the kernel
- updated version
- 1.4.2 removed efi steps
- 2.1.4 updated for kea services
- 6.3.3.8 updated
- 6.3.3.34 updated

## 1.0.5 updated to use goss > 0.4. - based on CIS v1.0.0

- updated ssh config to use more file module
- all file module test set to use new layout with path

## 1.0.4 updates and script - based on CIS v1.0.0

- multiple tests updates
- linting on spaces
- update of the run_audit script include version check of goss binary

## 1.0.3 sept25_updates - based on CIS v1.0.0

- [#22](https://github.com/ansible-lockdown/RHEL9-CIS-Audit/issues/22)
- [#23](https://github.com/ansible-lockdown/RHEL9-CIS-Audit/issues/23)
- [#24](https://github.com/ansible-lockdown/RHEL9-CIS-Audit/issues/24)

## 1.0.2

- Oracle linux support added
- updates to 5.3.7 sugroup
- vars 5.1.9 added thanks to @tpaiii3 [#18](https://github.com/ansible-lockdown/RHEL9-CIS-Audit/issues/18)
  - run_audit typo script resolved

## 1.0.1 improvements to sshd

Allow option to set sshd_config file
aligned with remediate

## 1.0 Based upon CIS 1.0.0 official release

aligned with remediate

## 0.3 CIS - v1.0.0

- many updates and fixes
  - mountpoint updates
  - regex and search improvements
  - greater consistency on control report
  - tested and working on rockylinux

## 0.2

- not all controls work with rhel8 releases any longer
  - selinux disabled 1.6.1.4
  - logrotate - 4.3.x

- aligned with rh8 v2.0
- removed iptables (not valid on rhel9)
- logrotate extended as separate package
- 1.6.1.4 - selinux disabled via config file no longer valid checked via boot in 1.6.1.2

## Initial

- Development testing only - not yet GA
- Based on RH8 CIS 1.0.1

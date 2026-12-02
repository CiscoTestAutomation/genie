November 2026
=============

November 24 - Genie v26.11
--------------------------



.. csv-table:: New Module Versions
    :header: "Modules", "Version"

    ``genie``, v26.11
    ``genie.lamp``, v26.11
    ``genie.libs.health``, v26.11
    ``genie.libs.clean``, v26.11
    ``genie.libs.conf``, v26.11
    ``genie.libs.filetransferutils``, v26.11
    ``genie.libs.ops``, v26.11
    ``genie.libs.parser``, v26.11
    ``genie.libs.robot``, v26.11
    ``genie.libs.sdk``, v26.11
    ``genie.telemetry``, v26.11
    ``genie.trafficgen``, v26.11




Changelogs
^^^^^^^^^^

genie
"""""
--------------------------------------------------------------------------------
                                      New                                       
--------------------------------------------------------------------------------

* genie cli
    * Modified command dependency loading
        * Move command-specific imports for develop, diff, dnac, learn, parser, run, shell, and undevelop out of module scope and into the initialization or execution paths that need them, reducing eager loading during CLI startup.
        * Load the Easypy runtime and Genie job when ``pyats run genie`` executes, and load the Genie harness from its help callback using the active runtime parser. Load ``pcall`` only for parallel ``genie learn`` execution.

--------------------------------------------------------------------------------
                                      Fix                                       
--------------------------------------------------------------------------------

* harness
    * Modified TestScript
        * Preserve the selected CLI connection strategy when generating default mappings for reconnects.
    * Modified Standalone
        * Preserve explicit mapping datafiles when initializing standalone triggers.
    * Modified common subsection discovery
        * Build source metadata from the loaded method for dictionary-style subsection entries, so section xrefs identify the implementation file and line.

* genie.utils.dq
    * Modified Dq
        * Improve large and deeply nested queries by sharing reconstruction and regex patterns within each operation, grouping excluded prefixes, and reducing repeated scalar key/value and level-containment scans.
        * Preserve query results, ordering, duplicates, conditions, list/tuple handling, and existing exception behavior.

* genie
    * Modified clean template markup
        * Preserve device-scoped ``%{self...}`` references supplied through clean arguments so they resolve after the template is merged with device data.

* genie.json.make_json
    * Modified MakeParsers
        * Defer sorting parser token lists until discovery completes and use hash sets for token de-duplication, reducing repeated sorting and linear membership scans during ``make json``.
        * Run parser JSON generation in an explicit spawn-context worker instead of relying on pyATS pcall's default process context.

* genie cli
    * Modified parser command
        * Import ``get_parser`` in ``ParserCommand.run``, where parser execution calls it. This preserves the deferred import while keeping the compiled/Cythonized command functional.

genie.libs.clean
""""""""""""""""
--------------------------------------------------------------------------------
                                      New                                       
--------------------------------------------------------------------------------

* clean
    * Run selected pyATS Health checks or a custom Health datafile around Clean stages.
    * Configure Health settings and stage filters under health_checks; checks are disabled by default.
    * Archive new artifacts through supported Health APIs and delete sources after verified copies.
    * Preserve custom stage processors when Health or recovery is enabled.
    * Roll failed Health checks into stage results and hide helper report entries.

--------------------------------------------------------------------------------
                                      Fix                                       
--------------------------------------------------------------------------------

* ios xe
    * Modified CopyToDevice
        * Keep image size checks on the configured source path while using the server short path for the transfer when supported.
    * Modified ConfigureManagement to accept physical management port settings and verify the management SVI on switched testbeds.

* iosxe
    * Modified SetControllerMode
        * Enable prompt recovery and use a configurable 600-second connection timeout for internal reconnects before and after the mode transition.
    * Modified SD-WAN recovery
        * Authenticate terminal servers before handling device boot prompts.
        * Handle telnet line endings and GRUB menus without sending premature console input.
        * Release console connections when recovery fails.
    * Modified InstallImage
        * Fixed false installation failures caused by prompt detection during automatic reload.
    * Modified CopyToDevice
        * Allow 300 seconds for destination directory listings before and after image copies.

* ios xe clean
    * Treat missing, ``None``, and empty-string stage image values as unset when applying image-management defaults, while preserving configured values when stage image overrides are disabled.

* clean/stages/iosxe
    * Modified CopyToDevice
        * Include copy timeout details in retry logs and failed step reasons.

* clean/stages
    * Fixed ``copy_to_linux`` so copies from a remote server preserve the requested destination filename.

* clean
    * Modified ConfigureInterfaces
        * Report skipped instead of passed when no configuration is generated.

genie.libs.filetransferutils
""""""""""""""""""""""""""""
--------------------------------------------------------------------------------
                                      New                                       
--------------------------------------------------------------------------------

* fileserver
    * Added temporary authenticated HTTPS transfers with a unique local certificate.

--------------------------------------------------------------------------------
                                      Fix                                       
--------------------------------------------------------------------------------

* fileutils
    * Keep the bundled package first and registered extensions after it in Genie's merged abstraction lookup. Later packages override earlier ones at the same OS/protocol path. The FileUtils factory searches the same package order in reverse within each path, while checking OS and protocol implementations before generic fallbacks.
    * Prevented transfers from starting when prerequisite setup fails and improved recovery of temporary configuration.
    * Corrected the reported destination after HTTPS fallback and filename retries.
    * Preserved structured copy results across APIC, Linux, and Junos.
    * Modified copyfile
        * Report copy timeouts with the command, device, configured timeout and elapsed time.

* iosxe
    * Modified FileUtils.deletefile
        * Quote file paths containing spaces with or without forced deletion.

* iosxe https
    * Removed automatic HTTP downgrade and device clock changes; devices must have a valid clock for certificate validation.
    * Restore source-interface settings and remove only transfer-owned trustpoints and host entries, honoring transfer VRFs and IPv4/IPv6 host syntax.
    * Preserve requested hostnames matching an exact DNS SAN before using legacy certificate common names, including certificates fetched through URL mappings.
    * Resolve DNS transfer addresses to literal IPs for temporary host entries, retaining explicit route/relay IP mappings and cleanup on resolution failure.
    * Keep controller-side certificate fetches separate from device-facing routes when SAN-preserved hostnames are reused across transfers or route changes.
    * Fail immediately on IOSXE invalid-command replies instead of treating the rejected transfer command as successful.
    * Bind IOS XE HTTP/S VRF transfers to an explicit or discovered management interface verified under the requested VRF, without an unsupported copy VRF suffix. Preserve and restore prior HTTP client source-interface configuration; binding setup and cleanup failures now fail these VRF transfers closed.

* http/https fileserver
    * Stream raw uploads through same-filesystem staging files and atomically replace destinations only after the complete body has been written.
    * Confine up to 40 concurrent requests to threads in the isolated server process; context shutdown stops active requests before removing staging.
    * Create missing served directories before startup.
    * Keep downloads available when upload staging cannot be created; uploads return HTTP 503 without reading request bodies.
    * Stream multipart uploads with python-multipart, retaining ordered target names and transfer-encoding decoding. Stage all parts before publishing; reject malformed or incomplete bodies without replacing destinations.
    * Modified
        * Create nested upload directories while keeping uploads inside the server root.
    * Preserve existing upload destination access permissions during atomic replacement, without retaining setuid/setgid bits. New raw and multipart uploads honor the process umask.

genie.libs.health
"""""""""""""""""
--------------------------------------------------------------------------------
                                      New                                       
--------------------------------------------------------------------------------

* health
    * Run optional built-in checks or custom Health datafiles during Clean.
    * Include failed Health checks in Clean stage results.
    * Hide empty processor phases and helper actions from Clean reports.
    * Include effective Health configuration and per-device results in run archives.

--------------------------------------------------------------------------------
                                      Fix                                       
--------------------------------------------------------------------------------

* pyats health
    * Export ``Health`` lazily while preserving its class identity, module path, abstraction registration, and ``DEFAULT_TOKENS`` wildcard import.
    * Avoid loading the health engine and Genie testbed/harness dependencies during job-help parser setup or disabled health runs; load them only when health processing is enabled. Health CLI flags, defaults, and enabled-run behavior remain unchanged. This reduces startup work for help-only jobs and tasks that do not run health checks.
    * Keep the optional telemetry availability flag accurate without loading telemetry code until it is used; missing or broken telemetry remains non-fatal.

genie.libs.sdk
""""""""""""""
--------------------------------------------------------------------------------
                                      New                                       
--------------------------------------------------------------------------------

* iosxe
    * Added generate_crypto_mldsa_key in iosxe/key/execute
        * Generate labeled ML-DSA keys for parameter sets 44, 65, and 87, with optional exportability and a configurable EXEC timeout.
    * Added configure_pki_mldsa_keypair
        * Bind an ML-DSA key and parameter set to a PKI trustpoint.
        * Validate arguments before device interaction and preserve device errors.
    * Added execute_redundancy_force_switchover_fp
        * redundancy force-switchover fp
    * Added unit test coverage for the new API.
    * Added configure APIs
        * configure_interface_tunnel_mode_gre_ip
        * configure_class_map_type_inspect_protocol
        * unconfigure_class_map_type_inspect_protocol
        * configure_parameter_map_type_regex
        * unconfigure_parameter_map_type_regex
        * configure_static_nat_interface_rule
        * unconfigure_static_nat_interface_rule
    * configure_spanningtree_mst_cost_on_interface
    * Added
        * configure_snmp_mib_flash_cache
            * API to Configure global cli ``snmp mib flash cache`` on device.
        * unconfigure_snmp_mib_flash_cache
            * API to Remove ``snmp mib flash cache`` global configuration, with an optional CLI timeout on device.
    * Added configure_access_list_permit_any_host
        * access-list {acl_id} permit {protocol} any host {host_ip} [{port_operation} {port}] [{flag}]
        * access-list {acl_id} permit {protocol} any any
    * Added unit test coverage for the new API.
    * configure_multicast_statistics_preferred
    * unconfigure_multicast_statistics_preferred
    * platform.execute
        * Add an API to clear generic QFP ALG statistics.
    * pagent.execute
        * Add an API to execute ordered TCPSE command sequences on Pagent devices.
    * running_config.configure
        * Return CLI output and raise SubCommandFailure when copying a file into running-config reports an IOS error.
    * Added reusable APIs for GDOI state and group registration
        * `clear_crypto_gdoi` clears GDOI state and handles the IOS confirmation prompt.
        * `configure_gdoi_registration_interface` configures a KS or GM registration interface.
    * Extended `configure_gdoi_group` so `sa_ipsec_tag=None` leaves the tag configuration unchanged.
    * Added reusable IPv6 neighbor APIs
        * `configure_ipv6_neighbor` and `unconfigure_ipv6_neighbor` add and remove a static neighbor.
    * Added reusable interface address APIs
        * `configure_interface_addresses` and `unconfigure_interface_addresses` manage IPv4 and IPv6 addresses.
    * Extended `configure_subinterface_dot1q_encapsulation` to configure an explicit subinterface number independently of the 802.1Q VLAN ID.
    * Added `configure_static_arp_vrf` and `unconfigure_static_arp_vrf` for static ARP entries in a VRF.
    * Added `configure_isakmp_keyring` and `unconfigure_isakmp_keyring` to manage ISAKMP keyrings with optional VRF context.
    * Added configure_policy_map_type_inspect_protocol and unconfigure_policy_map_type_inspect_protocol for protocol-specific inspection policies.
    * Added configure_policy_map_type_inspect_service_policy and unconfigure_policy_map_type_inspect_service_policy for attaching or detaching protocol-specific policies from inspect classes.
    * Added get_interface_packet_counters to return normalized input/output packet counters, with a Pagent CLI fallback when parsed counters are unavailable.
    * Added unit test coverage for the new APIs.
    * Exit policy-map configuration mode before deleting a protocol-specific inspect policy-map after removing its class-map.
    * cts.configure
        * Added reusable APIs for inline SGT, IKEv2 CTS SGT, VRF enforcement, interface SGT mapping, and legacy role-based ACL configuration with ordered ACEs and permission binding in one configure transaction.
    * nhrp.configure
        * Added APIs to configure IPv4 NHRP server-only and shortcut options.
    * platform.execute
        * Added APIs for terminal no-editing and QFP CTS datapath cache-data.
    * routing.configure
        * Support fully specified IPv4 static routes in a VRF with both an exit interface and next hop, including matching unconfiguration.
    * Added configure_password_encryption_aes
        * Enable AES password encryption without replacing the existing master key.
    * Added configure_radius_group_deadtime
        * Configure group-scoped RADIUS deadtime.
    * Added unconfigure_password_encryption_aes
        * Disable AES password encryption without deleting the existing master key.
    * Added unconfigure_radius_group_deadtime
        * Remove group-scoped RADIUS deadtime without changing the global timer.
    * Added ``configure_bgp_fast_external_fallover`` to enable fast external fallover under a specified BGP autonomous system.
    * Added verified runinfo collection options to health_core and health_crashinfo.
    * Preserve files from each filesystem's first successful scan and retain sources after failed transfers.
    * Report the copied artifact's resolved file path in collection results.
    * Added configure_pki_enforce_common_criteria
        * Enable PKI NDcPPv4.0 Common Criteria enforcement.
    * Added unconfigure_pki_enforce_common_criteria
        * Disable PKI NDcPPv4.0 Common Criteria enforcement.

* iosxr
    * get_snapshot
        * New api for getting snapshot from iosxr devices.

* ios
    * Added configure APIs
        * configure_interface_negotiation
        * configure_load_interval_on_interface
        * unconfigure_interface_ip
        * configure_ip_on_tunnel_interface
            * Configure IPv4 address, tunnel source, and tunnel destination on a tunnel interface.
        * configure_interface_tunnel_mode_gre_ip
        * configure_ip_mtu
        * unconfigure_ip_mtu
        * configure_ospf_networks
        * unconfigure_ospf_on_device
    * Updated static route APIs to support interface-based routes
        * configure_static_route
        * unconfigure_static_route
    * Added a reusable API to disable IP routing.

* linux
    * Added reusable APIs to configure an IPv4 interface, add or delete a route, start SIPp server and client scenarios, and terminate a named process.

* unconfigure_spanning_tree_mst_priority_configuration

* unconfig_switchport_voice_vlan

* ios xe
    * Added reusable APIs to
        * Clear IPv6 ACL counters and CEF tables.
        * Configure extended ACL entries with host-specific source and destination ports and standard access-list entries with optional logging.
        * Configure and remove NAT outside-source ACL-to-pool rules without ``add-route``, remove NAT pools by name, and remove inside-source interface rules with optional ``overload``.
        * Configure platform uRPF loose counters.
    * Added reusable APIs to
        * Configure and unconfigure static channel-group members and port-channel load-balancing.
        * Configure interface tunnel mode and tunnel-protection ranges.
        * Configure interface MAC accounting, QinQ service instances, and service-instance MAC ACLs.
        * Clear IPv4 interface statistics and remove configured IPv6 addresses from an interface.
    * Added reusable APIs to
        * Configure class-map match-any and policy-map class bandwidth and random-detect settings.
        * Configure PLIM QoS interface settings.
        * Configure T1 channel groups on T3 controllers.
    * Added reusable APIs to
        * Configure and remove OTV site settings, unicast or multicast overlays, bridge-domain aging, and delayed-deletion behavior.
        * Configure and remove ISAKMP keyrings, profiles, peers, crypto-map profiles, keepalive settings, and IPsec profiles on tunnel-interface ranges.
        * Clean up flow-MIB state.
    * Added
        * Generic management-service port configuration and restoration APIs
        * NETCONF-YANG SSH port configuration using the Genie status parser
        * Retry-safe endpoint restoration that preserves replacement tunnels
        * Endpoint restoration after a replacement tunnel is disconnected following proxy reconnection

* sdk apis
    * Added opt-in structured results and transfer verification to ``copy_from_device``, including resolved destination and transfer-size details.

--------------------------------------------------------------------------------
                                      Fix                                       
--------------------------------------------------------------------------------

* iosxe
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_disable_debug_all
        * test_api_enable_license_smart_authorization_return
        * test_api_enable_license_smart_clear_eventlog
        * test_api_execute_license_smart_save_usage_all_file
        * test_api_execute_license_smart_save_usage_rum_id_file
        * test_api_execute_license_smart_save_usage_unreported_file
        * test_api_execute_license_smart_trust_idtoken
        * test_api_execute_more_file_count
        * test_api_license_smart_factory_reset
        * test_api_execute_switch_renumber
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_configure_ipv6_dhcp_client_pd_on_interface
        * test_api_unconfigure_interface_span_cost
        * test_api_unconfigure_interface_split_horizon_eigrp
        * test_api_unconfigure_ipv4_dhcp_relay_helper_vrf
        * test_api_unconfigure_port_channel
        * test_api_configure_ip_prefix_list_description
        * test_api_configure_ip_prefix_list_seq
        * test_api_unconfigure_ip_prefix_list_deny_permit
        * test_api_clear_access_list_counters
        * test_api_clear_ip_reflexive_list
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Modified
        * Default local copy_to_device and copy_from_device to HTTPS when no protocol is specified. Configured-server protocols retain precedence; generic local defaults on other operating systems remain SCP.
    * Added the configure command for policy-map type control subscriber <string> for mapping
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_configure_object_list_schema_transfer_for_bulkstat
        * test_api_configure_snmp_server_enable_traps_power_ethernet_group
        * test_api_configure_snmp_server_host_trap
        * test_api_configure_snmp_server_manager
        * test_api_configure_snmp_server_view
        * test_api_disable_ietf_standard_snmp_link_traps
        * test_api_enable_ietf_standard_snmp_link_traps
        * test_api_unconfigure_debug_snmp_packets
        * test_api_unconfigure_logging_snmp_trap
        * test_api_unconfigure_snmp_server_enable_traps_power_ethernet_group
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Refactored the following MPLS API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_configure_administrative_weight
        * test_api_configure_explicit_path
        * test_api_configure_interface_path_selection_metric
        * test_api_configure_ldp_discovery_targeted_hello_accept
        * test_api_configure_member_vfi_on_vlan_configuration
        * test_api_configure_mpls_ldp_sync_under_ospf
        * test_api_configure_mpls_te_nsr
        * test_api_configure_rsvp_gracefull_restart
        * test_api_configure_template_pseudowire
        * test_api_debug_lfd_label_statistics
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_execute_app_hosting_appid
        * test_api_execute_apphosting_cli
        * test_api_execute_change_installed_application_state
        * test_api_execute_guestshell_enable
        * test_api_execute_install_application_bootflash
        * test_api_install_wcs_enable_guestshell
        * test_api_set_stack_mode
        * test_api_hw_module_filesystem_security_lock
        * test_api_hw_module_sub_slot_reload
        * test_api_hw_module_switch_usbflash_security_password
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Core and crashinfo cleanup now deletes source files only after a verified copy succeeds.
    * Default local copy_to_device and copy_from_device transfers to HTTPS when no protocol is specified; configured-server protocols retain precedence.
    * Use temporary local HTTPS certificates without downgrading to HTTP. Devices require a valid clock for certificate validation; explicit HTTP remains available.
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_config_smart_authorisation_request
        * test_api_config_smart_save_license_usage
        * test_api_execute_archive_config
        * test_api_execute_clear_ip_igmp_group
        * test_api_execute_clear_ipdhcp_snooping_database_statistics
        * test_api_execute_set_platform_hardware_fed_qos
        * test_api_execute_stack_power
        * test_api_platform_hardware_fed_switch_phy_debug
        * test_api_request_platform_software_trace_rotate_all
        * test_api_show_switch_redirect
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Modified configure_routing_ip_route_vrf
        * Added optional global_next_hop argument
        * ip route vrf {vrf} {ip_address} {mask} {interface} {dest_add} global
    * Modified unconfigure_routing_ip_route_vrf
        * Added optional global_next_hop argument
        * no ip route vrf {vrf} {ip_address} {mask} {interface} {dest_add} global
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_clear_active_punt_ios_cause
        * test_api_clear_ip_arp
        * test_api_clear_platform_qos_dscp_cos_counters_interface
        * test_api_clear_platform_qos_statistics_iif_id
        * test_api_clear_platform_qos_statistics_internal_cpu_policer
        * test_api_execute_clear
        * test_api_platform_software_fed_punt_cpuq_clear
        * test_api_clear_ipv6_mld_group
        * test_api_clear_ipv6_neighbors
        * test_api_clear_ipv6_pim_topology
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_configure_archive_path
        * test_api_configure_boot_system_switch_all_flash
        * test_api_unconfigure_stack_power_mode_redundant
        * test_api_unconfigure_stack_power_switch
        * test_api_unconfigure_stack_power_switch_power_priority
        * test_api_unconfigure_stackpower_stack
        * test_api_unconfigure_stackpower_stack_switch_standalone
        * test_api_unconfigure_time_range
        * test_api_unconfigure_udld_aggressive
        * test_api_unconfigure_udld_message_time
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_clear_ip_mfib_counters
        * test_api_clear_ip_pim_rp_mapping
        * test_api_execute_clear_parser_statistics
        * test_api_execute_clear_redundancy_history
        * test_api_execute_config_confirm
        * test_api_execute_issu_set_rollback_timer
        * test_api_execute_more_file
        * test_api_terminal_no_monitor
        * test_api_hardware_qfp_active_ipsec_data_drop_clear
        * test_api_hardware_qfp_active_statistics_drop_clear
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Modified device_recovery_boot
        * Fixed an IndexError that prevented recovery of IOS XE HA devices.
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_execute_monitor_capture_class_map
        * test_api_execute_monitor_capture_clear
        * test_api_execute_monitor_capture_limit_duration
        * test_api_execute_monitor_capture_start_capture_filter
        * test_api_execute_monitor_capture_vlan_in_match_any
        * test_api_execute_set_fnf_debug
        * test_api_execute_set_fnf_verbose
        * test_api_clear_interface_range
        * test_api_clear_ip_dhcp_snooping_binding_on_interface
        * test_api_configure_ip_dhcp_pool_host
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_execute_test_cable_diagnostics_tdr_interface
        * test_api_execute_test_fru_fake_insert
        * test_api_execute_test_idprom_fake_insert
        * test_api_execute_test_idprom_fake_remove
        * test_api_execute_test_platform_hardware_cman
        * test_api_execute_test_platform_hardware_fantray
        * test_api_execute_test_sfp_port_lpn_fake_insert
        * test_api_execute_test_sfp_port_lpn_fake_remove
        * test_api_execute_install_label
        * test_api_execute_platform_virtualization
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Modified config_ip_on_interface
        * Added client_id support for dhcp client-id configuration
    * Modified configure_ospf_networks
        * Added optional arguments for OSPF network configuration
    * Modified configure_global_route_replicate_from_vrf
        * Added ospf_process_id support for OSPF configuration
    * Modified configure_vrf_route_replicate_from_vrf
        * Added ospf_process_id support for OSPF configuration
    * Modified unconfigure_global_route_replicate_from_vrf
        * Added ospf_process_id support for OSPF configuration
    * Modified unconfigure_vrf_route_replicate_from_vrf
        * Added ospf_process_id support for OSPF configuration
    * Modified ``configure_dot1x_cred_profile_secure``
        * Restored ``passwd_type`` support for Type 6 credentials.
    * Modified configure_flow_monitor_cache_entry
        * Add an optional independent active timeout while preserving existing positional arguments and the previous equal-timeout default.
        * Retain the existing timeout argument name and positional order.
        * Allow active_timeout alone without configuring the inactive timer; require at least one timer value.
        * Cover separate timers, active-only configuration, existing positional and keyword calls, zero values, missing timers, and configuration failures.
    * Modified delete_unprotected_files
        * Quote and parse directory paths containing spaces during cleanup.
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_clear_fqdn_database_all
        * test_api_clear_fqdn_packet_stats
        * test_api_execute_clear_platform_software_product_analytics_report
        * test_api_execute_license_smart_sync_all
        * test_api_execute_show_license_boot_level_config
        * test_api_execute_show_license_dev_cert
        * test_api_execute_show_license_rum_id_telemetry
        * test_api_execute_test_license_smart_dev_cert_enable
        * test_api_execute_test_platform_sw_product_analytics_report
        * test_api_execute_test_platform_sw_product_analytics_send
    * Removed the mock_data.yaml files for these tests because they are no longer needed.
    * Added the configure command for netconf-yang feature candidate-datastore
    * Added the unconfigure command for netconf-yang feature candidate-datastore
    * Refactored the following API unit tests to use unittest.mock.Mock instead of mock_device_cli
        * test_api_unconfig_disable_ipv6_routing
        * test_api_configure_switch_provision
        * test_api_unconfigure_rip
        * test_api_execute_udld_tx_drop
        * test_api_execute_clear_dns_statistics
        * test_api_execute_test_ngdns_lookup
        * test_api_execute_clear_console
        * test_api_clear_cdp_table
        * test_api_platform_software_fed_fnf_sw_stats_clear
        * test_api_clear_mka_session
    * Removed the mock_data.yaml files for these tests because they are no longer needed.

* iosxr
    * Modified
        * get_snapshot applies custom filename prefixes and returns False when a local copy fails.

* nxos
    * Modified HA ISSU readiness verification
        * Require a System ready timestamp between the current ISSU start and device clock; fail on timeout before saving the post-ISSU configuration.
        * Allow per-trigger system_ready_timeout and system_ready_interval overrides, defaulting to 180 and 30 seconds.
        * Reject invalid readiness timings before ISSU and accept positive integer strings for timeout and interval settings.
    * Added verify_system_ready
        * Support NX-OS parsers that cannot resolve the filtered readiness command.
        * Verify a System ready log against a pre-trigger device clock, or the current boot for reload callers.
        * Reject invalid polling timings before querying the device and normalize positive integer strings to integers.

* utils
    * Modified
        * Explicit HTTP remains supported. HTTPS requires a valid device clock.
    * Add an optional return_filename result for local copies while preserving existing return values by default.
    * Log the selected FileUtils implementation for named-server copies.
    * Modified copy_to_device and copy_from_device
        * Release proxy relays after successful or failed transfers without overriding the transfer result.
    * Added get_socat_relay_args, get_socat_relay_owner_check and stop_proxy_relay in libs/utils/utils.py
        * Shared helpers for building, verifying and stopping proxy socat relays.
    * copy_from_device
        * Restore the established public positional order of return_result, verify_transfer, and remote_path_is_dir after port; append return_filename after these existing options. Structured results still take precedence over filenames.
    * Modified get_file_size_from_server and get_server_certificate_pem
        * Raise RuntimeError when a proxy relay cannot be started.

* sdk apis
    * Preserved legacy directory inference while adding an option to identify remote directory destinations explicitly.

* ios xe
    * Updated configure_management to accept physical_interface for switchport and media settings and use the management SVI for IP configuration and protocol sources. Legacy switched testbeds remain supported.
    * Updated configure_management_protocols to accept source_interface as the default Layer 3 source for supported protocols. Per-protocol interface overrides take precedence.
    * Updated configure_management_netconf to accept interface and use it for the SSH source.

* sdk
    * Added get_management_interface_settings_from_testbed to resolve the management interface from testbed values and explicit overrides. Platforms can return additional interface settings.
    * Modified free_up_disk_space
        * Use a fresh standby listing for HA space checks and file cleanup.
        * Fail HA space checks unless both active and standby have enough space.

* iosxe, iosxr, nxos, nxos aci, apic
    * Return the filename selected by copy_from_device for local show tech copies when return_filename=True, preserving the default True result.
    * Preserve False when collection or transfer fails.
    * Honor explicit destination filenames and transfer options.

* linux
    * Modified start_socat_relay, socat_relay and stop_socat_relay
        * Prevent relays from retaining proxy terminals.
        * Raise ValueError for an invalid protocol, address, port or PID before running any command.
    * Modified start_socat_relay
        * Return the proxy port and PID as int instead of str.
    * Modified stop_socat_relay
        * Added optional remote_ip, remote_port and protocol to stop the PID only while it still runs that relay.
    * Modified socat_relay
        * Return the proxy port as int instead of str.
        * Return None instead of raising TypeError when the relay cannot be set up.

* sdk/apis/utils
    * Modified copy_to_device and copy_from_device
        * Raise local copy errors instead of returning None and log failures without credentials.

genie.libs.parser
"""""""""""""""""
--------------------------------------------------------------------------------
                                      New                                       
--------------------------------------------------------------------------------

* iosxe
    * Added ShowLispMultihomingSiteIdValueServerPrefix
        * Supports ``show lisp multihoming site-id {site_id} server {prefix}``.
        * Supports ``show lisp multihoming site-id {site_id} server detail``.
    * Added ShowFlowMonitorCacheCount
        * Parse show flow monitor {name} cache | count {match}.
        * Require an explicit numeric count; reject blank or unrecognized output.
        * Add captured numeric-count output and empty-output coverage.
    * Added ShowPlatformSoftwareFedSwitchWdavcStileInfo
        * Parse show platform software fed switch {switch} wdavc function wdavc_stile_cp_show_info_ui.
        * Expose data-plane activation, graph count, request-queue state and response counters.
        * Add captured graph/queue output and empty-output coverage.
    * Added ShowPlatformSoftwareMemoryDatabaseFedObjects
        * Parse show platform software memory database fed switch {member}.
        * Aggregate created, destroyed and outstanding counts by object type.
        * Add captured object-counter output and empty-output coverage.
    * Added ShowLispMultihomingSiteIdAllDatabase
        * Supports ``show lisp multihoming site-id * database``.
    * Added ShowLispMultihomingSiteIdValueDatabase
        * Supports ``show lisp multihoming site-id {site_id} database``.
    * Modified ShowLispMultihomingSiteIdValueDatabase
        * Added support for ``show lisp multihoming site-id {site_id} database {prefix}``.
    * Added ShowIpMfibRouteCount
        * show ip mfib count
        * Returns per-group source and packet totals once under the group tree, alongside source forwarding counters.
    * Added ShowFlowcontrolInterface
        * Parses show flowcontrol interface output.
        * Captures send and receive flow-control admin/oper states and pause counters.
        * Supports legacy output with a single state column.
    * Added ShowEthernetServiceInstanceMacDynamicStatistics
        * show ethernet service instance id {service_instance_id} interface {interface} mac dynamic statistics
    * Added ShowPlatformSoftwareUrpfConfiguration
        * show platform software urpf FP active configuration {address_family} interface {interface}
    * Added ShowPlatformHardwareQfpActiveFeatureCefMplsUrpf
        * show platform hardware qfp active feature cef-mpls urpf {interface} {address_family}
    * Added ShowPlatformHardwareQfpActiveFeatureAclTree
        * show platform hardware qfp active feature acl tree
    * Added ShowPlatformHardwareQfpActiveFeatureAlgStatisticsSipL7dataCallid
        * show platform hardware qfp active feature alg statistics sip l7data callid {callid}
    * Added ShowPlatformSoftwareFedOifsetConfig for the active and switch active OIFSET config commands, parsing L3M Stats Prefer state and Route Max Entries under the layer3_max_scale key.
    * Added C9500X abstraction wrappers that inherit C9550 parsers for
        * show environment all
    * Added AcmReplaceDiff
        * acm replace {configlet_file} diff
    * Modified AcmReplaceValidate
        * Added support for the no-diff output
            * acm replace {configlet_file} validate
            * Config diff empty. No Diff to Validate/Apply
    * Added ShowPlatformHardwareQfpActiveFeatureAicEngineStatus
        * show platform hardware qfp active feature aic {protocol} engine status
    * Added ShowPlatformHardwareQfpActiveFeatureAicEngineAll
        * show platform hardware qfp active feature aic {protocol} engine all
    * Added ShowPlatformHardwareQfpActiveFeatureAicPolicyAll
        * show platform hardware qfp active feature aic {protocol} policy all
    * Added ShowPlatformHardwareQfpActiveFeatureAicPolicyLast
        * show platform hardware qfp active feature aic {protocol} policy last
    * Added ShowPlatformHardwareQfpActiveFeatureAicSmtpSigTableCurrent
        * show platform hardware qfp active feature aic smtp sig-table current
    * Added ShowPlatformHardwareQfpActiveFeatureAlgMemory
        * show platform hardware qfp active feature alg memory
    * Added ShowPlatformHardwareQfpActiveFeatureAlgStatisticsImap
        * show platform hardware qfp active feature alg statistics imap
    * Added optional enabled and disabled L3 multicast Stats capacities to ShowSdmPrefer while preserving the existing L3 multicast field and older output formats.
    * Modified ShowCryptoGdoiGmDataplanCounter
        * Added ``show crypto gdoi gm dataplane counters``.
        * Parse encrypt/decrypt, invalid-SA, encapsulation/decapsulation failure, and internal-error counters into distinct fields.
    * Added ShowLispMultihomingSiteIdAllServerDetail
        * Supports ``show lisp multihoming site-id * server detail``.
    * Added ShowPlatformOirStates
        * Parses show platform oir states.
        * Captures card type, provisioning, OIR state and configuration register.
        * Supports the optional FRU type, port count and state table on supported switches.
    * Added ShowLispMultihomingSiteIdValueServer
        * Supports ``show lisp multihoming site-id {site_id} server``.
        * The ``site_id`` argument accepts a numeric site ID or ``*``.
    * Added ShowLispMultihomingSiteIdValueInstanceIdValueServer
        * Supports ``show lisp multihoming site-id {site_id} instance-id {instance_id} server``.
        * The ``instance_id`` argument accepts a numeric instance ID or ``*``.
    * Added ShowLispMultihomingSiteIdValueInstanceIdValueServerDetail
        * Supports ``show lisp multihoming site-id {site_id} instance-id {instance_id} server detail``.
    * Added ShowLispMultihomingSiteIdValueStatistics
        * Supports ``show lisp multihoming site-id {site_id} statistics``.
    * Modified ShowLispMultihomingSiteId
        * Added support for peers whose state is reported as ``reachable``.
        * Normalized DF active and standby values as strings.
    * Added ShowPlatformSoftwareProcessListRPActiveName
        * show platform software process list RP active name {process}
    * Added ShowPlatformSoftwareIpActiveCefSummary
        * show platform software ip {slot} active cef summary
    * Added ShowPlatformSoftwareIpv6ActiveCefSummary
        * show platform software ipv6 {slot} active cef summary
    * Added ShowLispMultihomingSiteIdValueInstanceIdValueDatabase
        * Supports ``show lisp multihoming site-id {site_id} instance-id {instance_id} database``.
        * Supports ``show lisp multihoming site-id {site_id} instance-id * database``.
    * Added ShowLispMultihomingSiteIdValueInstanceIdValue
        * Supports ``show lisp multihoming site-id {site_id} instance-id {instance_id}``.
    * Added ShowLispMultihomingSiteIdValueInstanceIdAll
        * Supports ``show lisp multihoming site-id {site_id} instance-id *``.

* nxos
    * Added ShowIpv6MldSnoopingGroups
        * show ipv6 mld snooping groups
    * Added ShowBgpIpv6UnicastPrefix
        * show bgp ipv6 unicast {prefix}
    * Added ShowSystemMode
        * show system mode
    * Added ShowServiceAccelerationStatus
        * Allow direct parsing with optional detail or details selection.
        * Use a standard detail placeholder for fuzzy command lookup.
        * show service-acceleration status
        * show service-acceleration status detail
        * show service-acceleration status details
    * Added ShowServiceAccelerationHaStatus
        * Allow direct parsing without a command argument.
        * show service-acceleration high-availability status
    * Added ShowServiceAccelerationAgentStatus
        * Allow direct parsing without a command argument.
        * show system internal service-acceleration agent status
    * Added ShowInterfaceCountersBrief
        * Require the interface argument for direct parser calls.
        * show interface {interface} counters brief
        * Retain the displayed rate unit and each averaging interval.
    * Added ShowSasConsistencyChecker
        * Select the command through the vrf or vlan argument.
        * show consistency-checker service-acceleration vrf {vrf}
        * show consistency-checker service-acceleration vlan {vlan}
        * Retain every success, failure and warning, including VLAN ranges.
    * Added ShowSoftwareAuthenticityRunning
        * show software authenticity running
    * Added ShowPortSecurity
        * show port-security
    * Added ShowPortSecurityInterface
        * show port-security interface {interface}
    * Added ShowVrrpSummary
        * show vrrp summary
    * Added ShowFlowRtpErrorsActiveIpv4
        * show flow rtp errors active ipv4
    * Added ShowFipsStatus
        * show fips status
    * Added SlotDpuFlowSummary
        * slot {slot} dpu {dpu} quoted "dpctl show flow --summary"
        * slot {slot} dpu {dpu} dpctl show flow --summary
    * Added SlotDpuHaPeers
        * Normalize statistic names to snake_case.
        * slot {slot} dpu {dpu} quoted "dpctl hs ha peers show"
        * slot {slot} dpu {dpu} dpctl hs ha peers show
    * Added SlotDpuFlows
        * Treat header-only responses as empty parser output.
        * slot {slot} dpu {dpu} quoted "dpctl show flow"
    * Added SlotDpuPipelineStatistics
        * slot {slot} dpu {dpu} quoted "dpctl show pipeline statistics datapath-assist"
    * Added SlotDpuPortStatistics
        * Use canonical interface names for port counter keys.
        * slot {slot} dpu {dpu} quoted "pdsctl show port statistics"
    * Added ShowVpcConsistencyParametersGlobal
        * show vpc consistency-parameters global
    * Added ShowForwardingRouteSummary
        * show forwarding route summary
    * Added ShowL2Mroute
        * show l2 mroute
    * Added ShowSystemInternalDmeCandidateList
        * show system internal dme candidate-list
    * Added ShowVpcOrphanPorts
        * show vpc orphan-ports
    * Added ShowForwardingInternalTraceMfibV4RouteHistory
        * show forwarding internal trace mfib v4-route-history
    * Added ShowDockerboxStatus
        * show dockerbox status
    * Modified ShowIpIgmpSnoopingGroups
        * show ip igmp snooping groups vlan {vlan}
    * Modified ShowIpv6MrouteSummary
        * show ipv6 mroute summary count
    * Added ShowGrpcGnmiServiceStatistics
        * show grpc gnmi service statistics
    * Added ShowIpMrouteSharedTreeVrfAll
        * show ip mroute shared-tree vrf all
    * Added ShowBgpIpv4UnicastPathAttributeUnknown
        * show bgp ipv4 unicast path-attribute unknown
    * Added ServiceAccelerationAgentDpuHealth
        * Allow direct parsing without a command argument.
        * service system hypershield connect session ./agwctl show_dpu
    * Added ServiceAccelerationAgentPolicies
        * Allow direct parsing without a command argument.
        * service system hypershield connect session ./agwctl policies show
    * Added RunBashDockerPs
        * Allow direct parsing without a command argument.
        * run bash sudo docker ps
    * Added RunBashDockerImages
        * Allow direct parsing without a command argument.
        * run bash sudo docker images
        * Support legacy and ANSI-colored current image tables.
    * Added ShowRunningConfigAaa
        * show running-config aaa
        * Parse NX-OS and BIOS version values from the configuration header
    * Added ShowSegmentRoutingMplsIpv4ConnectedPrefixSidMap
        * show segment-routing mpls ipv4 connected-prefix-sid-map
    * Added ShowRunSecurityAll
        * show run security all
        * show running-config | include idle
    * Added ShowIpBgp
        * show ip bgp {route}
    * Modified ShowIpIgmpSnoopingGroups
        * show ip igmp snooping groups vlan 100 detail
    * Added ShowIpIgmpInternalHostProxySgCache
        * show ip igmp internal host-proxy sg-cache
    * Added ShowPortSecurity
        * show port-security

* utils
    * Modified parser command lookup
        * Added optional {argument_name:regex_pattern} constraints for standalone and embedded arguments, validated with a full regex match.
        * Preserved unconstrained arguments and allowed invalid regex constraints with a warning.
        * Added a 50 ms constraint-matching timeout using the regex dependency; timed-out matches and matcher failures warn and reject the candidate.
        * Updated command rendering and ambiguity resolution to handle constrained arguments, including regex quantifiers.

* iosxr
    * Added support for `show evpn ethernet-segment carving detail`
        * View which EVIs are elected or not elected as Designated Forwarder (DF) for each Ethernet Segment.
        * Supports output that omits the redundancy status.

--------------------------------------------------------------------------------
                                      Fix                                       
--------------------------------------------------------------------------------

* iosxe
    * Updated ShowRouteMapAllSchema schema
        * Support of 'match track <number>'
    * Updated ShowRouteMapAll class to parse and store track number
    * Modified ShowFlowMonitorCache and ShowFlowMonitorCacheRecord
        * Parse application names, connection-oriented keys, directions and endpoint counters.
        * Keep transport-first and connection-first records separate without overwriting explicit totals.
        * Preserve zero-based entry keys for transport-first output.
        * Recognize explicit no-cache output without treating blank output as a cleared cache.
        * Preserve existing commands and positional signatures.
        * Update expected results for newly parsed fields and preserved records.
        * Keep existing captured CLI output files unchanged.
    * Modified ShowPlatformSoftwareFedSwitchWdavcFlows
        * Retain HW/SW timer state alongside the existing timeout duration.
        * Preserve hardware/software coverage and add captured IPv6 output.
        * Update expected results for the newly parsed timer state.
    * Modified ShowPlatformSoftwareFedSwitchFnfFlowTableMonId
        * Expose WDAVC-awareness state alongside the existing flow fields.
        * Preserve command forms and support captured IPv4 and IPv6 rows.
        * Update expected results without changing existing captured outputs.
    * Modified ShowPlatformHardwareQfpActiveFeatureAlgMemory
        * Return no parsed data for empty or whitespace-only CLI output.
    * Modified ShowPlatformHardwareQfpActiveFeatureAicEngineStatus
        * Return no parsed data for empty or whitespace-only CLI output.
        * Correct the golden fixture to supply the required protocol argument.
    * Modified ShowPlatformHardwareQfpActiveFeatureAicEngineAll
        * Return no parsed data for empty or whitespace-only CLI output.
        * Correct the golden fixture to supply the required protocol argument.
    * Modified ShowPlatformHardwareQfpActiveFeatureAicPolicyAll
        * Return no parsed data for empty or whitespace-only CLI output.
        * Correct the golden fixture to supply the required protocol argument.
    * Modified ShowPlatformHardwareQfpActiveFeatureAicPolicyLast
        * Return no parsed data for empty or whitespace-only CLI output.
        * Correct the golden fixture to supply the required protocol argument.
    * Modified ShowPlatformHardwareQfpActiveFeatureAicSmtpSigTableCurrent
        * Return no parsed data for empty or whitespace-only CLI output.
    * Modified ShowPlatformSoftwareFedQosInterfaceSuperParser
        * Made IPv6 ACL ACE port fields optional when the command output omits them.
    * Modified ShowPlatformSoftwareFedSwitchWdavcFlows
        * Parse captured FL timer rows alongside the existing HW and SW forms.
        * Preserve unknown application names, non-final state, and packet counts.
        * Add golden coverage from captured unclassified flow output.
    * Modified ShowTrackSchema schema
        * Added prefix_length (int), vrf (str) and route_map (str)
        * Updated ShowTrack to match and store the new fields
    * Modified ShowCryptoIsakmpSa
        * Parse optional ISAKMP profile names following SA status.
    * Modified ShowPlatformHardwareQfpActiveInfrastructureBqsScheduleOutputDefaultInterface
        * Parse REM Schedule Info flow classes in QFP schedule output.
    * Modified ShowIpAccessLists
        * Parse standard ACL entries with logging and packet counters after wildcard bits.
    * Modified ShowIpInterface and ShowIpv6Interface
        * Parse uRPF counters.
    * Modified ShowCefInterfaceInternal
        * Parse IPv4 and IPv6 uRPF counters, including allow-self-ping and allow-default output.
    * Modified ShowPlatformSoftwareUrpfConfiguration
        * Parse multi-word interface flags.
    * Modified ShowPlatformConditions
        * Parse conditional debug state and feature output.
    * Modified ShowPlatformHardwareQfpActiveFeatureAlgStatisticsSipL7data
        * Parse call IDs from SIP ALG l7data output.
        * show platform hardware qfp active feature alg statistics sip l7data
    * Modified ShowPolicyMapInterface
        * Allow class-map output that omits a ``Match:`` line while preserving existing parsed fields.
        * Accept nested ``police.rate_bps`` and ``police.burst_bytes`` values in three-level policies.
    * Modified ShowCryptoEli
        * Parse output without global hardware fields or engine capability details while retaining parsed IPsec session counts.
    * Modified ShowWirelessInterfaceSummary
        * Added support for output that omits the NAT-IP Address column.
    * Modified ShowPolicyMapTypeInspectPmap
        * Allow inspect policy classes without an action line in the parser output.
    * Modified ShowPolicyMapTypeInspectZonePair
        * Allow actionless class-map statistics and counters in the parser output.
    * Modified ShowPolicyMapTypeInspectZonePairSessions
        * Allow class-map entries without a class-map action.
    * Modified ShowPlatformHardwareQfpActiveFeatureAlgStatisticsPop3
        * Parse the device's alternate spelling of the fragmented packet counter and include after-match counters.
    * Modified ShowLogging
        * Parse wrapped IOS syslog summaries and the IOS exception logging label.
        * Accept IOS-XE output that omits the persistent logging section.
    * Added ShowTrackRoute class to support 'show track ip|ipv6 route
    * Updated ShowTrack class
        * Support of 'show track <number>'
        * Extended state_description parsing to capture slash-separated values such as static/0/1
    * Modified ShowCryptoPkiCertificateVerbose
        * Accept certificates without a Key Usage extension while preserving existing parsed fields.
        * Add captured router self-signed certificate coverage without the extension.
    * Modified ShowInterfaceCounters
        * Always use the schema-defined ``port`` top-level key.
        * Added regression coverage for the reported C9500 output and Port-channel table headings.
    * Modified ShowCryptoGdoiGroup
        * Accept REG_GM lines with the optional ``(client_reg enabled)`` suffix.
        * Parse time-based anti-replay interval output.
    * Modified ShowEnvironmentAll for Catalyst 9300-family platforms
        * Updated the p1_2_3 regex to parse parenthesized airflow direction text, such as ``Front to Back (Port Inlet)``.
    * Modified ShowNveInterfaceDetail parser
        * Updated p5 regex and added optional field num_l2vni_cp_auto.
    * Modified ShowInterfacesSwitchport parser
        * Updated p11 regex.
    * Modified ShowPlatformSoftwareFedSwitchActivePtpDomain parser
        * Updated p2 and p4 regex as per the new format.
    * Modified ShowPlatformSoftwareFedSwitchActiveipecrexactroutesourceipdestinationip parser
        * Updated cli to accept ipv4 and ipv6 addresses.
    * Corrected blank-output handling in
        * ShowAdjacencyTunnelTunnelInternal
        * ShowCryptoAutovpnSession
        * ShowCryptoAutovpnSessionPeerno
        * ShowCryptoIsakmpSa
        * ShowCryptoIsakmpSaDetail
        * ShowCryptoPkiServerRequests
        * ShowCryptoPkiTimerDetail
        * ShowCryptoSocketsInternal
        * ShowIpDhcpBindingActiveCount
        * ShowNat64MappingsDynamic
        * ShowNat64StatisticsPrefixStateful
        * ShowPlatformHardwareIomdEthernetControllersPhyHistogram
        * ShowPlatformHardwareQfpActiveClassificationFeatureTcamUsage
        * ShowPlatformHardwareQfpActiveInfrastructureBqsStatus
        * ShowPlatformSoftwareFedActiveSdmFeature
        * ShowPlatformSoftwareFedIpIgmpSnoopingGroup
        * ShowRedundancyrpr
        * ShowSdwanTenantOmpPeers
        * ShowSdwanTenantOmpRoutes
        * ShowSdwanTenantSumary
        * ShowTemplateBrief
        * ShowTemplateInterfaceBindingTarget
        * ShowTemplateTemplate
        * ShowSdwanBfdHistory
        * ShowPlatformSoftwareFedPuntEntries
        * ShowPlatformSoftwareSteeringPolicyPermissions
        * ShowPlatformSoftwareSteeringPolicyService
        * ShowPlatformSoftwareSteeringPolicyServiceAll
        * ShowPlatformSoftwareSteeringPolicySummary
        * ShowVersion
        * ShowNveVni
        * ShowIpv6MldSnoopingMrouter
        * ShowIpIgmpSnoopingGroupsVlanHosts
        * ShowDeviceSensor
        * ShowCtsRolebasedSgtMapIp
        * ShowPlatformSoftwareFirewallRPActiveZones
        * ShowLispSessionCapabilityRLOC
        * ShowLispEthernetMapCachePrefix
    * Modified ShowIpv6MldSnoopingGroups
        * Honor supplied output without executing a device command.
    * Modified ShowPlatformSoftwareFirewallRPActiveZones
        * Attach the declared schema and allow absent parameter-map values.
    * Modified ShowLispEthernetMapCachePrefix
        * Register its schema with string address keys and retain output shape.
    * Modified ShowNat64StatisticsPrefixStateful
        * Honor supplied output and initialize the command before execution.
    * Corrected argument-specific empty fixtures for
        * ShowLispNamedServicesSubscriptionPrefix
        * ShowPlatformSoftwareObjectManagerF0Object
        * ShowPolicyFirewallSessionsPlatformV6SourceAddress
        * ShowPlatformSoftwareFirewallRPActiveVrfPmapBinding
        * ShowPlatformSoftwareFirewallRPActiveZones
        * ShowPlatformSoftwareObjectManagerF0ObjectIdentifier
        * ShowLispSessionCapability
        * ShowLispSessionCapabilityRLOC
        * ShowLispNamedServicesPublicationPrefix
        * ShowLispNamedServicesPublisher
        * ShowLispNamedServicesServer
        * ShowLispNamedServicesServerDetail
        * ShowLispNamedServicesServerSubscription
        * ShowLispNamedServicesServerSubscriptionPrefix
        * ShowLispNamedServicesSubscriber
        * ShowLispNamedServicesSubscription
        * ShowLispV6PublicationPrefix
        * ShowLispV4PublicationPrefix
        * ShowLispEthernetARServerSubscriptionPrefix
        * ShowLispEthernetARSubscription
        * ShowLispEthernetMapCache
        * ShowLispEthernetMapCachePrefix
        * ShowLispEthernetSubscription
        * ShowL2vpnEvpnVpwsVc
        * ShowIpv6MldSnoopingGroups
        * ShowDeviceSensor
    * Modified ShowPlatformSoftwareSteeringPolicyService
        * Corrected the active-switch argument in existing fixtures.
    * IE3K
        * Modified ShowFacilityAlarmStatus
            * Return no parsed data for blank CLI output.
    * RV1
        * Modified ShowProcessesCpuPlatformSorted
            * Corrected the golden fixture's Python dictionary syntax.
    * Modified ShowClassMapTypeInspect
        * Parse protocol-specific inspect class-map output, including the protocol, class-map name, match criteria, ID, and match statements.
    * Modified ShowPlatformSoftwareFedSwitchActivePbrInfoRouteMap
        * sequence_list made as optional.
    * Modified ShowCryptoIpsecSaInterface
        * p19 and p22 regular expressions updated.
    * Modified ShowIpNatStatistics
        * p3 regular expression updated to match the portchannel and sub interfaces correctly.
    * Updated ShowIpAccessLists parser to parse protocol-only role-based ACL ACEs
    * Modified ShowMerakiConfigUpdater
        * Added optional local_config_change_count (int) and last_local_config_change (str) fields in the output.
        * Preserve N/A when no local config change has occurred.
        * Retain support for output without these fields on older images.
    * Modified ShowPlatformSoftwareFedSwitchFnfFlowTableMonId
        * Parse flow tuples, packet and byte counters, creation and last-hit timestamps, and summary counts.
        * Accept explicit empty-ASIC output without an internal-monitor header.
        * Preserve existing command forms, positional arguments, and internal-monitor range output.
        * Add captured populated, zero-counter stale, and empty-ASIC golden coverage.
        * Accept captured flow rows ending with direction alone and retain the optional input/output direction.

* nxos
    * Modified ShowInterface
        * Add optional service_acceleration_dpu from observed Hardware output.
    * Modified ShowPortChannelDatabase
        * Support service-port-channel headers and service-Ethernet members.
        * Preserve existing positional output arguments and interface schema.
    * Modified ShowIpMrouteSummary
        * show ip mroute {group} summary
        * Added support for quoted and unquoted VRF headers.
        * Preserved direct command execution for default, VRF, and count summary forms.
    * Modified ShowEnvironment
        * Return no parsed data for blank CLI output.
    * Modified ShowNveInterfaceDetail
        * Moved a valid device output from empty to golden fixtures.

* iosxr
    * Modified ShowRedundancy
        * Added key <nsr_ready> into the schema.
        * Split pattern <p3_2> into <p3_4> and <p3_5> so the 'Standby node in <node> is NSR-<state>' line is stored under <nsr_ready> instead of overwriting <ready>. Output that reports both 'is ready' and 'is NSR-ready' previously kept only the NSR value, which made a ready standby indistinguishable from one that is not NSR ready. This changes the value reported under <ready> for such output.
        * Updated patterns <p3_4> and <p3_5> to accommodate the negated forms 'is not ready' and 'is not NSR-ready', which were previously dropped because the state could not span the space. <ready> and <nsr_ready> now report the negated state verbatim, so consumers must compare the value rather than test for the key's presence.
    * Modified ShowRedundancySummary
        * Updated regex pattern <p1> to accept 'NSR:Ready' without a space, as reported by NCS 5500/5700 and 8000 series.
        * Stopped discarding an 'Active/Primary Standby/Backup' row whose standby is 'N/A'. The row is now kept unless the node already has a standby recorded, so a chassis with no standby yields a node entry rather than an empty result.
        * Always report <redundancy_communication> when any node was parsed. It was previously emitted only for rows carrying a detail suffix, so it was absent from single-RP output.
    * Modified ShowControllersOptics
        * Parse N/A values in lane laser bias, TX power, and RX power fields.
    * Modified ShowControllersCoherentDSP
        * Added parsing for newer coherentDSP output with Bandwidth, LOS-P, FLEXO alarms, Q-Factor, Q-Margin, and C_FEC mode.
        * Parse any alarm code in KEY = value lines instead of fixed alarm groupings.
    * Modified ShowLslibCacheOspfLinksAttributes
        * Return no parsed data for blank CLI output.
    * Modified ShowOspfv3TopologyPrefixes
        * Corrected Python booleans and numeric area keys in the golden fixture.
    * Modified ShowBgpNeighborsAdvertisedCount
        * Corrected the neighbor-not-found empty fixture filename.
    * Modified ShowEvpnEthernetSegmentDetail, ShowEvpnEthernetSegmentEsiDetail, and ShowEvpnEthernetSegmentPrivate
        * Made <main_port.redundancy> optional because some IOS-XR output omits the Redundancy line. When present, the value is still parsed as before.

* utils
    * Modified folder-based parser unittests
        * Discover parser classes with golden fixtures when cli/empty is absent.
        * Generate an in-memory empty-output test when no empty fixtures exist.
        * Run every empty fixture and preserve argument and filename validation.
        * Added blank-output regressions for parsers exposed by discovery.
        * Accept only SchemaEmptyParserError as a passing empty-output result.
        * Report AttributeError as an unexpected parser error.

* cheetah
    * Modified ShowVersion
        * Return no parsed data for blank CLI output.

* ios
    * Modified ShowVersion
        * Inherit the corrected IOSXE blank-output handling.

* asa
    * Modified ShowNameif
        * Return no parsed data for blank output before invoking parsergen.
    * Modified ShowFailover
        * Return no parsed data for blank output before invoking parsergen.

* viptela
    * Modified ShowOrchestratorReverseProxyMapping
        * Return no parsed data for blank CLI output.

--------------------------------------------------------------------------------
                                    Modified                                    
--------------------------------------------------------------------------------

* iosxe
    * Modified ShowDeviceTrackingAnchors
        * Added optional VLAN status parsing for READY and NOT-READY outputs.
        * Updated fixtures to cover READY and NOT-READY VLAN status.

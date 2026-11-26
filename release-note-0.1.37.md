# Zyxel Nebula OpenAPI Release Note
**Version**: `0.1.36` → `0.1.37`

## Executive Summary
This release introduces significant enhancements across device management, network monitoring, and API functionality. Key updates include:

*   **Enhanced Device Management**: Added capabilities to rename devices across the organization and retrieve real-time configuration status and public IP information.
*   **Real-time Monitoring**: Introduced new endpoints for obtaining current station information from Access Points and establishing remote SSH connections to devices.
*   **Centralized MAC User Management**: Expanded cloud authentication features with comprehensive CRUD operations for MAC users at both organizational and site levels.
*   **Streamlined Switch Port Configuration**: Implemented a robust set of endpoints for managing switch port profiles, including creation, listing, updating, deletion, and assignment.
*   **Data Model Refinements**: Several data models have been introduced or updated to support these new features, including additions to `DeviceFirmwareStatus` and `SwitchPortSetting` schemas.

## New Endpoints

### Tag: ap
The `ap` tag introduces capabilities for real-time monitoring of Access Points.

#### Get Access Point Current Stations
- **Method**: `GET`
- **Path**: `/v1/nebula/{siteId}/ap/{devId}/current-stations`
- **Description**: - Query the AP directly for the stations associated right now, same as "Current stations" in the NCC live tools.
- The AP is queried in real time, so the response may take tens of seconds.
- Requires the privilege to use the AP monitoring live tool on the site.
- Returns 523 when the AP is offline or does not respond, and 504 when the live tool itself times out.

### Tag: organizations
The `organizations` tag expands device and user management at the organizational level.

#### Update Device Name
- **Method**: `PATCH`
- **Path**: `/v1/nebula/organizations/{orgId}/device/{devId}`
- **Description**: - Rename a device in the organization, including a device not assigned to any site.
- Requires the privilege to configure the organization's devices.

#### Update Device Names
- **Method**: `PATCH`
- **Path**: `/v1/nebula/organizations/{orgId}/devices`
- **Description**: - Rename up to 100 devices in the organization, including devices not assigned to any site.
- Every device must belong to the organization, otherwise nothing is renamed.
- Check `updated` per device: false means that device kept the returned `name`.
- Requires the privilege to configure the organization's devices.

#### Get Org Mac Users
- **Method**: `GET`
- **Path**: `/v1/nebula/organizations/{orgId}/cloud-auth/mac-users`
- **Description**: Get Org Mac Users

#### Create Org Mac Users
- **Method**: `POST`
- **Path**: `/v1/nebula/organizations/{orgId}/cloud-auth/mac-users`
- **Description**: Create Org Mac Users

#### Update Org Mac User
- **Method**: `PUT`
- **Path**: `/v1/nebula/organizations/{orgId}/cloud-auth/mac-users/{macAddress}`
- **Description**: Update Org Mac User

#### Delete Org Mac User
- **Method**: `DELETE`
- **Path**: `/v1/nebula/organizations/{orgId}/cloud-auth/mac-users/{macAddress}`
- **Description**: Delete Org Mac User

### Tag: sites
The `sites` tag introduces live tools functionality and MAC user management at the site level, along with device status retrieval.

#### Establish Remote Ssh
- **Method**: `POST`
- **Path**: `/v1/nebula/{siteId}/livetool/{devId}/remote-ssh`
- **Description**: - Establish a remote SSH connection to the device, same as "Remote SSH" in the NCC live tools.
- Each call opens a new connection, available for about 30 minutes. Connect to the returned IP and port with an
  SSH client, and reuse them instead of calling again.
- Requires the privilege to use the remote CLI live tool on the site.
- Calls are rate limited per API key: at most 5 calls per device in 30 minutes, and 1 call per second across
  devices. Failed calls also count, and ports 22 and 443 share the same limit. Over the limit returns 429 with
  body {"error_msg": "..."}; the X-RateLimit-Remaining header shows the calls left for the device.
- Returns 422 when the device model or firmware does not support Remote SSH.
- Returns 502 when the remote SSH service fails to open the connection.
- Returns 523 when the device is unreachable. Some device types still return an IP and port while offline, and
  the SSH client then fails to connect.

#### Get Site Mac Users
- **Method**: `GET`
- **Path**: `/v1/nebula/{siteId}/cloud-auth/mac-users`
- **Description**: Get Site Mac Users

#### Create Site Mac Users
- **Method**: `POST`
- **Path**: `/v1/nebula/{siteId}/cloud-auth/mac-users`
- **Description**: Create Site Mac Users

#### Update Site Mac User
- **Method**: `PUT`
- **Path**: `/v1/nebula/{siteId}/cloud-auth/mac-users/{macAddress}`
- **Description**: Update Site Mac User

#### Delete Site Mac User
- **Method**: `DELETE`
- **Path**: `/v1/nebula/{siteId}/cloud-auth/mac-users/{macAddress}`
- **Description**: Delete Site Mac User

#### Get Device Config Status And Public Ip
- **Method**: `GET`
- **Path**: `/v2/nebula/{siteId}/devices/config-status-and-public-ip`
- **Description**: - Configuration status and public IP of every device in the site, same as the NCC device lists.
- Values are cached per site: public IP for up to 5 minutes, configuration status for up to 1 minute.

### Tag: sw
The `sw` tag introduces comprehensive management for Switch Port Profiles.

#### List Switch Port Profiles
- **Method**: `GET`
- **Path**: `/v1/nebula/{siteId}/sw/port-profiles`
- **Description**: List Switch Port Profiles

#### Create Switch Port Profiles
- **Method**: `POST`
- **Path**: `/v1/nebula/{siteId}/sw/port-profiles`
- **Description**: Create Switch Port Profiles

#### Get Switch Port Profile
- **Method**: `GET`
- **Path**: `/v1/nebula/{siteId}/sw/port-profile/{portProfileId}`
- **Description**: Get Switch Port Profile

#### Update Switch Port Profile
- **Method**: `PUT`
- **Path**: `/v1/nebula/{siteId}/sw/port-profile/{portProfileId}`
- **Description**: Update Switch Port Profile

#### Delete Switch Port Profile
- **Method**: `DELETE`
- **Path**: `/v1/nebula/{siteId}/sw/port-profile/{portProfileId}`
- **Description**: Delete Switch Port Profile

#### List Ports Using Profile
- **Method**: `GET`
- **Path**: `/v1/nebula/{siteId}/sw/port-profile/{portProfileId}/ports`
- **Description**: List Ports Using Profile

#### Assign Port Profile To Port
- **Method**: `PUT`
- **Path**: `/v1/nebula/{siteId}/sw/{devId}/port-settings/{portNum}/port-profile`
- **Description**: Assign Port Profile To Port

## Schema Changes

### Updated Schemas
### DeviceFirmwareStatus
- `stableVersion`: Newly added field.
- `firmwareTrunk`: Newly added field.
- `nextUpgradeTime`: Newly added field.
- **Affected Endpoints**: `GET` `/v1/nebula/organizations/{orgId}/firmware-status`, `GET` `/v1/nebula/{siteId}/firmware-status`

### SwitchPortSetting
- `portProfileId`: Newly added field.
- **Affected Endpoints**: `GET` `/v1/nebula/{siteId}/sw/{devId}/port-settings`

### New Enums
- `APClientSecurityType`
- `AllowedVlanTypeEnum`
- `CloudAuthAuthLevelEnum`
- `SpanningTreeGuardEnum`
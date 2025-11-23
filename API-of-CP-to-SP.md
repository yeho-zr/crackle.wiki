### User Group  Interface Information
* Interface Name: Add/Delete Target User Group
* Function Description: Each request can only operate one type of user group members. Supported user group types are DEFAULT, MSISND, SRC_IP, IMEI, BTS

| Field Name | Type  | Required | Description                                                                                        |
| ---------- | ----- | -------- | -------------------------------------------------------------------------------------------------- |
| operation  | int   | Yes      | Operation Type (enum):<br>1. ADD (Add target user group)<br>2. DELETE (Delete target user group)   |
| type       | int   | Yes      | User Group Type (enum):<br>1. MSISND<br>2. SRC_IP<br>3. IMEI<br>4. BTS                             |
| group      | int   | Yes      | User Group ID                                                                                      |
| group_type | int   | Yes      | User Group Type (enum):<br>1. DEFAULT<br>2. EXPRESSION                                             |
| members    | array | No       | Member list, element format must comply with the corresponding type rules (see "Type Rules" below) |

* Type Rules Description

| User Group Type | Member Format Requirement                                          | Example                                |
| --------------- | ------------------------------------------------------------------ | -------------------------------------- |
| DEFAULT         | Generic identifier (no specific user defined)                      | ["default"]                            |
| MSISND          | (9-11)-digit mobile number (numbers only)                          | ["18612345432", "13987654321"]         |
| SRC_IP          | IPv4 address format (xxx.xxx.xxx.xxx)                              | ["192.168.100.200", "10.0.0.5"]        |
| IMEI            | 15-digit number (International Mobile Equipment Identity standard) | ["351265439874567", "861234567890123"] |
| BTS             | Base station identifier (numbers only, typically 12-15 digits)     | ["4600112348765", "4600298765432"]     |

* Interface Examples
1. Add User Group
> `{
>   "operation": "1",
>   "type": "1",
>   "group": "10001",
>   "group_type": "1",
>   "members": ["18612345432", "13887654321", "13912345678"]
> }`

> `{
>   "code": 200,
>   "message": "success",
>   "data": {
>     "operation": "1",
>     "type": "1",
>   }
> }`

2. Delete User Group
> `{
>   "operation": "2",
>   "type": "1",
>   "group": "10001",
>   "group_type": "1",
>   "members": []
> }`

> `{
>   "code": 200,
>   "message": "success",
>   "data": {
>     "operation": "2",
>     "type": "1",
>   }
> }`

### Service Template Interface Information
* Interface Name: Add/Delete Service Template
* Function Description: Bind service templates to user groups. Each call can only bind one service template to one user group. For one-to-many scenarios, call this interface multiple times.

| Field Name                 | Type    | Required | Description                                                         |
|---------------------|-------|------|------------------------------------------------------------|
| operation           | int   | Yes    | Operation Type (enum):                                                 |
|                     |       |      | 1 = ADD (Add service template)                                            |
|                     |       |      | 2 = DELETE (Delete service template)                                         |
| target_group        | int   | Yes    | Target User Group ID (e.g., 1001, 2005)                                      |
| template_id         | int   | Yes    | Service Template ID (e.g., 5001, 6003)                                       |
| service_type        | int   | Yes    | User Group Type (enum):                                                |
|                     |       |      | 1 = DEFAULT (All traffic)                                          |
|                     |       |      | 2 = DST_IP (Destination IP address)                                       |
|                     |       |      | 3 = L7_PROTOCOL (Layer 7 protocol)                                      |
|                     |       |      | 4 = DOMAIN (Domain name)                                             |
|                     |       |      | 5 = APP_CLASS (Application category)                                        |
|                     |       |      | 6 = APP (Specific application)                                              |
|                     |       |      | 7 = URI (URI path and parameters)                                         |
|                     |       |      | 8 = CONTENT (Content characteristics)                                          |
| service_element     | array | Yes    | Member list, format must comply with the business rules corresponding to service_type (see "Service Template Rules")                  |
| template_priority   | int   | Yes    | Service Template Priority (Higher number means higher priority, e.g., 1-10)                                  |
| action              | int   | Yes    | Action Type (enum):                                                 |
|                     |       |      | 1 = ACL (Access Control)                                              |
|                     |       |      | 2 = BW_LIMITATION (Bandwidth Limitation)                                    |
|                     |       |      | 3 = REDIRECT (Redirect)                                          |
|                     |       |      | 4 = MIRROR (Traffic Mirroring)                                           |
| action_parameter    | array | Yes    | Action parameter list, format must comply with the rules corresponding to action (see "Action Parameter Rules")                        |
| condition           | int   | Yes    | Condition Type (enum):                                                 |
|                     |       |      | 1 = ALWAYS (Permanently effective)                                           |
|                     |       |      | 2 = DURATION (Trigger by duration)                                        |
|                     |       |      | 3 = DATE_TIME (Trigger by date/time)                                     |
|                     |       |      | 4 = REPEAT (Trigger by frequency/repetition)                                        |
|                     |       |      | 5 = VOLUME (Trigger by traffic volume)                                          |
| condition_parameter | array | Yes    | Condition parameter list, format must comply with the rules corresponding to condition (see "Condition Parameter Rules"); Can be empty array [] when condition=1 |

Service Template Rules

| Service Template Type      | Chinese Name         | Format Requirement                                                                      | Example                                             |
|-------------|--------------|---------------------------------------------------------------------------|------------------------------------------------|
| DEFAULT     | Unspecified traffic type, all traffic | No specific format, used to identify matching all traffic (member list is empty array)                                                | []                                             |
| DST_IP      | Destination IP Address     | Supports IPv4 (xxx.xxx.xxx.xxx) or IPv6 (xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx) format | ["192.168.100.1", "2001:db8::1234"]            |
| L7_PROTOCOL | Layer 7 Protocol         | Predefined numerical values corresponding to standard network layer 7 protocols (e.g., 1=HTTP, 2=HTTPS, 3=FTP, etc.)                                | [1, 2, 3, 4]                                   |
| DOMAIN      | Domain Name           | Complies with domain name specification (composed of letters, numbers, hyphens, includes top-level domain, e.g., .com, .cn, etc.)                                   | ["example.com", "baidu.com", "mail.qq.com"]    |
| APP_CLASS   | Application Category         | Predefined numerical values corresponding to application classification (e.g., 1=streaming, 2=game, 3=email, etc.)                              | [1, 2, 3, 4]                                   |
| APP         | Specific Application         | Predefined numerical values corresponding to specific applications (e.g., 1=youtube, 2=whatsapp, 3=facebook, etc.)                         | [1, 2, 3, 4]                                   |
| URI         | URI Path and Parameters    | Complies with URI specification (can include path, query parameters, fragment, etc., e.g., "/api/v1/user", "?id=123#part")                  | ["/api/login", "?type=video", "/download#zip"] |
| CONTENT     | Content Characteristics         | Characteristic strings in traffic content (can include Chinese, English, numbers, and symbols, e.g., "verify_code=123")                           | ["verify_code=123", "login", "file_size"]      |

Action Parameter Rules

| Action Type          | Chinese Name | Parameter Description                                          | Example                                  |
|---------------|------|-----------------------------------------------|-------------------------------------|
| ACL           | Access Control | acl_action: Access control action (0=permit, allow; 1=deny, block)      | [{"acl_action": 0}]                 |
| BW_LIMITATION | Bandwidth Limitation | ul_mbr: Uplink maximum bandwidth (unit: kbps); dl_mbr: Downlink maximum bandwidth (unit: kbps) | [{"ul_mbr": 1000, "dl_mbr": 1000}]  |
| REDIRECT      | Redirect  | redirect_to: Redirect destination (must be a valid URL or domain name)              | [{"redirect_to": "www.google.com"}] |
| MIRROR        | Traffic Mirroring | mirror_to: Mirror target port (e.g., network interface name "eth10" or port number)        | [{"mirror_to": "eth10"}]            |

Condition Parameter Rules

| Condition Type      | Chinese Name            | Parameter Description                                                                  | Example                                                                |
|-----------|-----------------|-----------------------------------------------------------------------|-------------------------------------------------------------------|
| ALWAYS    | No time/scenario restrictions, permanently effective | No parameters                                                         | []                                                                |
| DURATION  | Trigger rule by set duration       | value: Trigger duration (unit: seconds)                                                      | [300]                                                             |
| DATE_TIME | Trigger by specified date/time    | s_datetime: Start timestamp (Unix timestamp); e_datetime: End timestamp (Unix timestamp)                 | [{"s_datetime": 189999995, "e_datetime": 199999995}]              |
| REPEAT    | Trigger by set frequency/repetition       | weekly: Days of the week to trigger (1-7, corresponding to Monday to Sunday); s_time: Start time (0-23, hour); e_time: End time (0-23, hour) | [{"weekly": [1,2,5,6], "s_time": [6,12,18], "e_time": [8,14,20]}] |
| VOLUME    | Trigger by traffic volume or count      | s_volume: Start traffic volume (unit: KB); e_volume: End traffic volume (unit: KB)                             | [{"s_volume": 10000, "e_volume": 20000}]                          |

Interface Example

> `{
>   "operation": 1,
>   "target_group": 1001,
>   "template_id": 5001,
>   "service_type": 2,
>   "service_element": ["192.168.100.1", "2001:db8::1234"],
>   "template_priority": 5,
>   "action": 2,
>   "action_parameter": [{"ul_mbr": 1000, "dl_mbr": 2000}],
>   "condition": 1,
>   "condition_parameter": []
> }
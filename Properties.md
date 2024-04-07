## Dynamic Properties
pyRACF will dynamically create a property for every recordtype it parses from the IRRDBU00 unload. All these properties will return a DataFrame of that recordtype. The column-names in these DataFrames are the same as the the record-descriptions from the [IBM Documentation](https://www.ibm.com/docs/en/zos/2.5.0?topic=records-irrdbu00-record-types). For instance, the unloaded basic-user-information ([record Type 200](https://www.ibm.com/docs/en/zos/2.5.0?topic=utility-user-record-formats)) will have a column-name USBD_NAME to contain the "User ID as taken from the profile name".

Below you will find all the properties for all the recordtypes

| Record Type   |      Property      |  Desciption |
|----------|---------------|-------|
| 0100 | `.groups` | Record type of the Group Basic Data record (0100). |
| 0101 | `.subgroups` | Record type of the Group Subgroups record (0101). |
| 0102 | `.connects` | Record type of the Group Members record (0102). |
| 0103 | `.groupUSRDATA` | Record type of the Group Installation Data record (0103). |
| 0110 | `.groupDFP` | Record type of the Group DFP Data record (0110). |
| 0120 | `.groupOMVS` | Record type of the Group OMVS Data record (0120). |
| 0130 | `.groupOVM` | Record type of the Group OVM Data record (0130). |
| 0141 | `.groupTME` | Record type of the Group TME Data record (0141). |
| 0151 | `.groupCSDATA` | Record type of the Group CSDATA custom fields (0151). |
| 0200 | `.users` | Record type of the User Basic Data record (0200). |
| 0201 | `.userCategrories` | Record type of the User Categories record (0201). |
| 0202 | `.userClasses` | Record type of the User Classes record (0202). |
| 0203 | `.groupConnect` | Record type of the User Group Connections record (0203). |
| 0204 | `.userUSRDATA` | Record type of the User Installation Data record (0204). |
| 0205 | `.connectData` | Record type of the User Connect Data record (0205). |
| 0206 | `.userRRSFDATA` | Record type of the RRSF data record (0206). |
| 0207 | `.userCERTname` | Record type of the user certificate name record (0207). |
| 0208 | `.userAssociationMapping` | Record type of the User Associated Mappings record (0208). |`.
| 0209 | `.userDistributedIdMapping` | Record type of the User Associated Distributed Mappings `.record (0209). |
| 020A | `.userMFAfactor` | Record type of the user Multifactor authentication data record (0`.20A). |
| 020B | `.userMFApolicies` | Record type of the user Multi-factor authentication policies `.record (020B) |
| 0210 | `.userDFP` | Record type of the User DFP data record (0210). |
| 0220 | `.userTSO` | Record type of the User TSO Data record (0220). |
| 0230 | `.userCICS` | Record type of the User CICS Data record (0230). |
| 0231 | `.userCICSoperatorClasses` | Record type of the User CICS Operator Class record (0231). |.
| 0232 | `.userCICSrslKeys` | Record type of the User CICS RSL keys record (0232). |
| 0233 | `.userCICStslKeys` | Record type of the User CICS TSL keys record (0233). |
| 0240 | `.userLANGUAGE` | Record type of the User Language Data record (0240). |
| 0250 | `.userOPERPARM` | Record type of the User OPERPARM Data record (0250). |
| 0251 | `.userOPERPARMscope` | Record type of the User OPERPARM Scope record (0251). |
| 0260 | `.userWORKATTR` | Record type of the User WORKATTR Data record (0260). |
| 0270 | `.userOMVS` | Record type of the User Data record (0270). |
| 0280 | `.userNETVIEW` | Record type of the user NETVIEW segment record (0280). |
| 0281 | `.userNETVIEWopclass` | Record type of the user OPCLASS record (0281). |
| 0282 | `.userNETVIEWdomains` | Record type of the user DOMAINS record (0282). |
| 0290 | `.userDCE` | Record type of the user DCE data record (0290). |
| 02A0 | `.userOVM` | Record type of the user OVM data record (02A0). |
| 02B0 | `.userLNOTES` | Record type of the LNOTES data record (02B0). |
| 02C0 | `.userNDS` | Record type of the NDS data record (02C0). |
| 02D0 | `.userKERB` | Record type of the User KERB segment record (02D0). |
| 02E0 | `.userPROXY` | Record type of the user PROXY record (02E0). |
| 02F0 | `.userEIM` | Record type of the user EIM segment record (02F0). |
| 02G1 | `.userCSDATA` | Record type of the user CSDATA custom fields record (02G1). |
| 1210 | `.userMFAfactorTags` | Record type of the user Multifactor authentication factor configuration data record (1210). |
| 0400 | `.datasets` | Record type of the Data Set Basic Data record (0400). |
| 0401 | `.datasetCategories` | Record type of the Data Set Categories record (0401). |
| 0402 | `.datasetConditionalAccess` | Record type of the Data Set Conditional Access record (0402). |
| 0403 | `.datasetVolumes` | Record type of the Data Set Volumes record (0403). |
| 0404 | `.datasetAccess` | Record type of the Data Set Access Record (0404). |
| 0405 | `.datasetUSRDATA` | Record type of the Data Set Installation Data Record (0405). |
| 0406 | `.datasetMember` | Record type of the Data Set Member Data Record (0406). |
| 0410 | `.datasetDFP` | Record type of the Data Set DFP Data record (0410). |
| 0421 | `.datasetTME`| Record type of the Data Set TME Data Record (0421). |
| 0431 | `.datasetCSDATA` | Record type of the Data Set CSDATA custom fields record (0431). |
| 0500 | `.generals` | Record type of the General Resource Basic Data record (0500). |
| 0501 | `.generalTAPEvolume` | Record type of the General Resource Tape Volume Data record (0501). |
| 0502 | `.generalCategories` | Record type of the General Resources Categories record (0502). |
| 0503 | `.generalMembers` | Record type of the General Resource Members record (0503). |
| 0504 | `.generalTAPEvolumes` | Record type of the General Resources Volumes record (0504). |
| 0505 | `.generalAccess` | Record type of the General Resource Access record (0505). |
| 0506 | `.generalUSRDATA` | Record type of the General Resource Installation Data record (0506). |
| 0507 | `.generalConditionalAccess` | Record type of the General Resources Conditional Access record (0507). |
| 0508 | `.DistributedIdFilter` | Record Type of the Filter Data record (0508). |
| 0509 | `.DistributedIdMapping` | Record Type of the General Resource Distributed Identity Mapping Data record (0509). |
| 0510 | `.SESSION` | Record type of the General Resources Session Data record (0510). |
| 0511 | `.SESSIONentities` | Record type of the General Resources Session Entities record (0511). |
| 0520 | `.DLFDATA` | Record type of the General Resources DLF Data record (0520). |
| 0521 | `.DLFDATAjobnames` | Record type of the General Resources DLF Job Names record (0521). |
| 0530 | `.generalSSIGNON` | Record type of the SSIGNON data record (0530). |
| 0540 | `.STDATA` | Record type (0540). |
| 0550 | `.SVFMR` | Record type (0550). |
| 0560 | `.CERT` | Record type of the Certificate Data record (0560). |
| 0561 | `.CERTreferences` | Record type of the Certificate References record (0561). |
| 0562 | `.KEYRING` | Record type of the Key Ring Data record (0562). |
| 0570 | `.TME` | Record type of the general resource TME data record (0570). |
| 0571 | `.TMEchild` | Record type of the general resource TME child record (0571). |
| 0572 | `.TMEresource` | Record type of the general resource TME resource record (0572). |
| 0573 | `.TMEgroup` | Record type of the general resource TME group record (0573). |
| 0574 | `.TMErole` | Record type of the general resource TME role record (0574). |
| 0580 | `.KERB` | Record type of the general resource KERB segment record (0580). |
| 0590 | `.PROXY` | Record type of the general resource PROXY record (0590). |
| 05A0 | `.EIM` | Record type of the general resource EIM segment record (05A0). |
| 05B0 | `.ALIAS` | Record type of the general resource ALIAS group record (05B0). |
| 05C0 | `.CDTINFO` | Record type of the general resource CDTINFO data record (05C0). |
| 05D0 | `.ICTX` | Record type of the general resource ICTX segment record (05D0). |
| 05E0 | `.CFDEF` | Record type of the general resource CFDEF data record (05E0). |
| 05F0 | `.SIGVER` | Record type of the general resource SIGVER data record (05F0). |
| 05G0 | `.ICSF` | Record type of the general resource ICSF record (05G0). |
| 05G1 | `.ICSFsymexportKeylabel` | Record type of the general resource ICSF key label record (05G1). |
| 05G2 | `.ICSFsymexportCertificateIdentifier` | Record type of the general resource ICSF certificate identifier record (05G2). |
| 05H0 | `.MFA` | Record type of the Multifactor factor definition data record (05H0) |
| 05I0 | `.MFPOLICY` | Record type of the Multifactor Policy Definition data record (05I0). |
| 05I1 | `.MFPOLICYfactors` | Record type of the user Multifactor authentication policy factors record (05I1). |
| 05J1 | `.generalCSDATA` | Record type of the General Resources CSDA custom fields record (05J1). |
| 05K0 | `.IDTFPARMS` | Record type of the Identity Token data record (05K0). |
| 05L0 | `.JES` | Record type of the JES data record (05L0). |
| 1560 | `.CERTname` | Record type of the general resource certificate information record (1560). |

## Static Properties

### `.status`
The `.status` property will return a JSON with the current state of the class.

    {
        'status': <current_state>], 
        'input-lines': <lines_in_irrdbu00_unload>, 
        'lines-read': <lines_read>, 
        'lines-parsed': <lines_parsed>, 
        'lines-per-second': <lines_per_second>, 
        'parse-time': <total_parse_time>
    }

The status field can have the following values:

| Status | Meaning |
| ------ | ------- | 
| Initial Object | RACF class has been instantiated, input-lines has a value |
| Error | Something went wrong |
| Still parsing your unload | pyRACF is busy parsing your input, lines-parsed shows progress |
| Optimizing tables | Parsing is done, pyRACf is now creating indexes etc. for faster lookups |
| Ready | All done, you can start querying. |

### `.specials`
The `.specials` property will return a "USBD" DataFrame (users) with all users that have the 'special attribute' set. Effectively this is the same as the result from

    r.users.loc[r.users['USBD_SPECIAL'] == 'YES']

### `.operations`
Like the `.specials` property but now all the users that have the 'operations attribute' set will be returned.

### `.auditors`
Returns a DataFrame with all users that have the 'auditor attribute'

### `.revoked`
Returns a DataFrame with all revoked users.

### `.groupsWithoutUsers`
Returns a DataFrame with all groups that do not have user connects. (EmptyGroups)

### `.uacc_read_datasets`
Returns a DataFrame with all datasetdefinitions that have a Universal Access of 'READ'

### `.uacc_update_datasets`
Returns a DataFrame with all datasetdefinitions that have a Universal Access of 'UPDATE'

### `.uacc_control_datasets`
Returns a DataFrame with all datasetdefinitions that have a Universal Access of 'CONTROL'

### `.uacc_alter_datasets`
Returns a DataFrame with all datasetdefinitions that have a Universal Access of 'ALTER'

### `.SSIGNON`
Returns a combined DataFrame of the DataFrames `.generalSSIGNON` en `.generals`

### `.orphans`
Returns a tuple of `.datasetAccess`-DataFrame and `.generalAccess`-DataFrame with entries that have non-existing authid's.
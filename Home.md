# pyRACF background

pyRACF was written for the sole purpose of being able to work with RACF
confugurations from a python runtime.

At its core pyRACF converts every recordtype from an IRRDBU00-unload
into its own Panda DataFrame. These DataFrames can be saved as ‘pickle-files’
in order to work with the same data without having to parse the IRRDBU00-unload again.

Using the python interactive shells, pyRACF allows you to
make queries on your RACF database and explore its structure.

For instance, there’s a function called `.revoked()` that will
instantly return a dataframe of user records (recordtype 200,
USBD) containing all the users that have been revoked.



# Contents:

* [pyRACF background](Home.md)
* [Release notes](ReleaseNotes.md)
  * [Summary of changes](ReleaseNotes.md#summary-of-changes)
* [Installation](Installation.md)
  * [Full control installation](Installation.md#full-control-installation)
  * [Jupyter Notebook](Installation.md#jupyter-notebook)
* [Load RACF data](LoadData.md)
  * [Unload a RACF database](LoadData.md#unload-a-racf-database)
  * [Parsing](LoadData.md#parsing)
  * [Fancy Parsing](LoadData.md#fancy-parsing)
* [Data Table Properties](DataFrames.md)
  * [Connect information](DataFrames.md#connect-information)
  * [Extra fields added](DataFrames.md#extra-fields-added)
  * [What are the field names?](DataFrames.md#what-are-the-field-names)
  * [Data Table Indices](DataFrames.md#data-table-indices)
  * [Data selection methods](DataFrames.md#data-selection-methods)
  * [Analytic Properties](DataFrames.md#analytic-properties)
* [Methods to select specific entries](SpecificEntryFrames.md)
  * [`ProfileSelectionFrame`](SpecificEntryFrames.md#pyracf.profile_publishers.ProfileSelectionFrame)
* [Methods to use on DataFrames](Methods.md)
  * [Selection Methods](Methods.md#selection-methods)
  * [Pandas Methods](Methods.md#pandas-methods)
  * [Data presentation methods](Methods.md#data-presentation-methods)
* [Printable and python object attributes](PrintPythonAttributes.md)
  * [Group Structure Properties](PrintPythonAttributes.md#group-structure-properties)
  * [Status Properties](PrintPythonAttributes.md#status-properties)
* [Verify RACF profiles using Rules](RuleVerifier.md)
  * [Running a verification](RuleVerifier.md#running-a-verification)
  * [Rules example](RuleVerifier.md#rules-example)
  * [Rules syntax](RuleVerifier.md#rules-syntax)
  * [Domains example](RuleVerifier.md#domains-example)
  * [Verify access controls on APF libraries](RuleVerifier.md#verify-access-controls-on-apf-libraries)
  * [Identify orphans in access control lists](RuleVerifier.md#identify-orphans-in-access-control-lists)
  * [Methods and classes for RuleVerifier](RuleVerifier.md#module-pyracf.rule_verify)
* [pyracf](source/modules.md)
  * [pyracf package](source/pyracf.md)
* [pyracf package](source/pyracf.md)
  * [Submodules](source/pyracf.md#submodules)
  * [pyracf.frame_filter module](source/pyracf.md#module-pyracf.frame_filter)
  * [pyracf.getOffsets module](source/pyracf.md#pyracf-getoffsets-module)
  * [pyracf.group_structure module](source/pyracf.md#module-pyracf.group_structure)
  * [pyracf.profile_field_rules module](source/pyracf.md#module-pyracf.profile_field_rules)
  * [pyracf.profile_frame module](source/pyracf.md#module-pyracf.profile_frame)
  * [pyracf.profile_publishers module](source/pyracf.md#module-pyracf.profile_publishers)
  * [pyracf.racf_functions module](source/pyracf.md#module-pyracf.racf_functions)
  * [pyracf.rule_verify module](source/pyracf.md#module-pyracf.rule_verify)
  * [pyracf.utils module](source/pyracf.md#module-pyracf.utils)
  * [pyracf.xls_writers module](source/pyracf.md#module-pyracf.xls_writers)
  * [Module contents](source/pyracf.md#module-pyracf)


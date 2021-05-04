UCERF3 (and potentially other forecast) data is stored in a zip file format, this page describes how to parse these zip files. If you are using Java, a parser is already written in OpenSHA via the scratch.UCERF3.utils.FaultSystemIO class.

## Zip File Contents

The following files constitute a Fault System Solution. See File Formats below for descriptions and implementation details for each format.
| File Name | File Format | Optional? | Description |
| --- | --- | --- | --- |
| fault_sections.xml | [XML](#fault-section-data-xml-file) | no | This XML file describes each sub section in the Fault System. These indexes will be referred to in the rup_sections.bin file when defining ruptures. |
| grid_sources.xml | [XML](#grid-sources-xml-file) | yes | This XML file, if present, gives gridded seismicity MFDs at each node in the region that this solution covers. |
| grid_sources_reg.xml | [XML](#grid-sources-xml-file) | yes | This XML file, if present, gives the region associated with gridded seismicity MFDs. Used in conjunction with grid_sources.bin and a more space efficient alternative to grid_sources.xml |
| grid_sources.bin | [Double array list binary](#grid-sources-binary-file) | yes | This binary file, if present, gives gridded seismicity MFDs at each node in the region described in grid_sources_xml. |
| info.txt | ASCII | yes | This text file, if present, contains metadata describing the solution. |
| mags.bin | [Double array binary](#double-array-binary-file) | no | This file gives magnitudes for each rupture. It contains one double value for each rupture index, in order. |
| rakes.bin | [Double array binary](#double-array-binary-file) | no | This file gives average rakes for each rupture. It contains one double value for each rupture index, in order. |
| rates.bin | [Double array binary](#double-array-binary-file) | no | This file gives annualized rates for each rupture. It contains one double value for each rupture index, in order. |
| rup_areas.bin | [Double array binary](#double-array-binary-file) | no | This file gives areas for each rupture in SI units (square meters). It contains one double value for each rupture index, in order. |
| rup_lengths.bin | [Double array binary](#double-array-binary-file) | yes | This file, if present, gives lengths for each rupture in SI units (meters). It contains one double value for each rupture index, in order. |
| rup_mfds.bin | [MFD Binary](#mfd-binary-file) | yes | This file, if present, gives magnitude frequency distributions for each rupture. It contains one function (consisting of an x value and y value data array) for each rupture index, in order. |
| rup_sections.bin | [Integer array list binary](#integer-arraylist-binary-file) | no | This lists the sub sections involved in each rupture. It consists of numRuptures arrays, each of which lists the sub sections indexes (as defined in fault_sections.xml) for that rupture |
| sect_areas.bin | [Double array binary](#double-array-binary-file) | yes | This file, if present, gives areas for each fault sub section in SI units (square meters). It contains one double value for each sub section index, in order. |
| sect_slips.bin | [Double array binary](#double-array-binary-file) | yes | This file, if present, gives slip rates after any aseismic and subseismogenic reductions for each fault sub section in SI units (square meters). It contains one double value for each sub section index, in order. |
| sect_slips_std_dev.bin | [Double array binary](#double-array-binary-file) | yes | This file, if present, gives standard deviations of slip rates after any aseismic and subseismogenic reductions for each fault sub section in SI units (square meters). It contains one double value for each sub section index, in order. |
| sub_seismo_on_fault_mfds.bin | [MFD Binary](#mfd-binary-file) | yes | This file, if present, gives subseismogenic magnitude frequency distributions for each sub section. It contains one function (consisting of an x value and y value data array) for each sub section index, in order. |
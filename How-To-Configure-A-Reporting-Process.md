## IFSSimReporter Tutorial

### How to configure the reporting preferences that will be used during a reporting process
Through this tutorial, you will create a new *experiment-configuration file* (or configure an existing one) that can be used by IFSSimReporter to perform a reporting process with the results of similarity comparisons.

The steps to create (or modify) the experiment-configuration file are as follows:

1. Create a new file named `experiment-tutorial.xml` and paste the following code -- you can also modify the section `<ComparisonProcessParams/>` in an existing experiment-configuration file.
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <ExperimentConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <!-- IFSBuilder Params -->
  	<BuildingProcessParams/>
    <!-- IFSComparer Params -->
    <ComparisonProcessParams/>
    <!-- IFSSimReporter Params -->
    <ReportingProcessParams>
  		<SimilaritiesFile/>
  		<ReferencesFile/>
  		<ReferentSimilarityMeasure/>
  		<GNUPlotExecFile/>
  		<PDFLatexExecFile/>
  		<WorkingDir/>
  		<ReportsDir/>
  		<ChartsFileFormat/>
  		<TablesFileFormat/>
  		<Report/>
  		<mIndexReferentMeasure/>
	</ReportingProcessParams>
  </ExperimentConfig>
  ```
2. Replace `<SimilaritiesFile/>` in the experiment-configuration file with the value specified in `ComparisonProcessParams/SimilaritiesFile`. For example:
`<SimilaritiesFile>/home/output/similarities.csv</SimilaritiesFile>`.

3. Replace `<ReferencesFile/>` in the experiment-configuration file with the value specified in `ComparisonProcessParams/ReferencesFile`. For example:
`<ReferencesFile>/home/output/references.xml</ReferencesFile>`.

4. Replace `<ReferentSimilarityMeasure/>` in the experiment-configuration file with the similarity measure that will be used as a point of reference. For example:
`<ReferentSimilarityMeasure>AoD</ReferentSimilarityMeasure>`.

5. Replace `<GNUPlotExecFile/>` in the experiment-configuration file with the path of `gnuplot`. For example:
`<GNUPlotExecFile>/usr/bin/gnuplot</GNUPlotExecFile>`.

6. Replace `<PDFLatexExecFile/>` in the experiment-configuration file with the path of `pdflatex`. For example:
`<PDFLatexExecFile>/usr/bin/pdflatex</PDFLatexExecFile>`.

7. Replace `<WorkingDir/>` in the experiment-configuration file with a directory where the log of a reporting process and other temporal files will be stored.

8. Replace `<ReportsDir/>` in the experiment-configuration file with a directory where the reports will be stored.

9. Replace `<ChartsFileFormat/>` in the experiment-configuration file with one of the following formats: `pdf`, `latex`, `png`.  For example: `<ChartsFileFormat>pdf</ChartsFileFormat>`.

10. Replace `<TablesFileFormat/>` in the experiment-configuration file with one of the following formats:  `latex`, `txt` `csv`.  For example: `<TablesFileFormat>latex</TablesFileFormat>`.

11. Replace `<Report/>` in the experiment-configuration file with one of the following types:  `mIndices_AllCategoriesTable`, `SimVsOppLinearModel_AllCategoriesChart` `SimVsOppLinearModel_SpecificCategoryChart` or `ConsolidatedReport`.  For example: `<Report>ConsolidatedReport</Report>`.

12. Replace `<mIndexReferentMeasure/>` in the experiment-configuration file with the similarity measure that will be used as a point of reference for computing the m-Index of each similarity measure. For example:
`<mIndexReferentMeasure>AoD</mIndexReferentMeasure>`.

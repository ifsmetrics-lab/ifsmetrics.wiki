## IFSComparer Tutorial

### How to configure the scenarios, categories and similarity measures that will be used during a comparison process
Through this tutorial, you will create a new *experiment-configuration file* (or configure an existing one) that can be used by IFSComparer to perform a comparison process with IFSs representing experience-based evaluations.

The configuration in this tutorial assumes that IFSs have been already derived according to the following settings:

Each of the derived IFSs represents a collection of `50` experience-based evaluations about the level to which newswire stories in the RCV1-v2 dataset belong to the categories `E11`, `ECAT`, `GJOB` according to the following scenarios:

- Scenario `R0`, which does not include opposite examples.
- Scenario `R25`, which includes 25% of opposite examples.
- Scenario `R50`, which includes 50% of opposite examples.
- Scenario `R75`, which includes 75% of opposite examples.
- Scenario `R100`, which includes 100% of opposite examples.

The similarity measures to be used in this tutorial are `AoD` (Agreement on Decision) and `XVBr` with `alpha = 0.5`.

The steps to create (or modify) the experiment-configuration file are as follows:

1. Create a new file named `experiment-tutorial.xml` and paste the following code -- you can also modify the section `<ComparisonProcessParams/>` in an existing experiment-configuration file.
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <ExperimentConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <!-- IFSBuilder Params -->
  	<BuildingProcessParams/>
    <!-- IFSComparer Params -->
    <ComparisonProcessParams>
        <nDocumentsInEvaluationBatch/>
        <Sources/>
        <Scenarios/>
        <Categories/>
        <Measures/>
        <IFSsDir/>
        <ReferentScenario/>
        <SimilaritiesFile/>
        <ReferencesFile/>
        <WorkingDir/>
    </ComparisonProcessParams>  
    <!-- IFSSimReporter Params -->
  	<ReportingProcessParams/>
  </ExperimentConfig>
  ```
2. Replace `<nDocumentsInEvaluationBatch/>` in the experiment-configuration file with `<nDocumentsInEvaluationBatch>50  </nDocumentsInEvaluationBatch>`. This is the number of IFS-elements in each derived IFS.

3. Replace `<Sources/>` in the experiment-configuration file with the sources used during the building process specified in this tutorial, that is:

  ```xml
  <Sources>
    <Source>
      <!-- This is an identifier of the source -->
      <Code>1</Code>
      <!-- This file contains newswire stories used during the evaluation process. Although it is not used during the comparison process, it is used as a reference.  -->
      <DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_test_pt0.dat</DocumentsFile>
      <!-- This is the number of newswire stories used from this source -->
      <nDocuments>500</nDocuments>
    </Source>
    <Source>
      <!-- This is an identifier of the source -->
      <Code>2</Code>
      <!-- This file contains newswire stories used during the evaluation process. Although it is not used during the comparison process, it is used as a reference.  -->
      <DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_test_pt1.dat</DocumentsFile>
      <!-- This is the number of newswire stories  used from this source -->
      <nDocuments>500</nDocuments>
    </Source>
    <Source>
      <!-- This is an identifier of the source -->
      <Code>3</Code>
      <!-- This file contains newswire stories used during the evaluation process. Although it is not used during the comparison process, it is used as a reference.  -->
      <DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_test_pt2.dat</DocumentsFile>
      <!-- This is the number of newswire stories that will be used from this source -->
      <nDocuments>500</nDocuments>
    </Source>
    <Source>
      <!-- This is an identifier of the source -->
      <Code>4</Code>
      <!-- This file contains newswire stories used during the evaluation process. Although it is not used during the comparison process, it is used as a reference.  -->
      <DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_test_pt3.dat</DocumentsFile>
      <!-- This is the number of newswire stories that will be used from this source -->
      <nDocuments>500</nDocuments>
    </Source>
  </Sources>

  ```
4. Replace `<Scenarios/>` in the experiment-configuration file with the scenarios used during the building process specified in this tutorial, that is:

  ```xml
  <Scenarios>
     <Scenario>
       <!-- This is the identifier of this scenario -->
       <Code>R0</Code>
       <!-- This is a description of this scenario -->
       <Description>R0</Description>
       <!-- This is the percentage (0%) of opposite examples included in this scenario -->
       <OppositesPercentage>0</OppositesPercentage>
     </Scenario>
     <Scenario>
       <!-- This is the identifier of this scenario -->
       <Code>R25</Code>
       <!-- This is a description of this scenario -->
       <Description>R25</Description>
       <!-- This is the percentage (25%) of opposite examples included in this scenario -->
       <OppositesPercentage>0.25</OppositesPercentage>
     </Scenario>
     <Scenario>
       <!-- This is the identifier of this scenario -->
       <Code>R50</Code>
       <!-- This is a description of this scenario -->
       <Description>R50</Description>
       <!-- This is the percentage (50%) of opposite examples included in this scenario -->
       <OppositesPercentage>0.5</OppositesPercentage>
     </Scenario>
     <Scenario>
       <!-- This is the identifier of this scenario -->
       <Code>R75</Code>
       <!-- This is a description of this scenario -->
       <Description>R75</Description>
       <!-- This is the percentage (75%) of opposite examples included in this scenario -->
       <OppositesPercentage>0.75</OppositesPercentage>
     </Scenario>
     <Scenario>
       <!-- This is the identifier of this scenario -->
       <Code>R100</Code>
       <!-- This is a description of this scenario -->
       <Description>R100</Description>
       <!-- This is the percentage (100%) of opposite examples included in this scenario -->
       <OppositesPercentage>1</OppositesPercentage>
     </Scenario>
  </Scenarios>

  ```
5. Replace `<Categories/>` in the experiment-configuration file with the categories used during the building process specified in this tutorial, that is:

  ```xml
  <Categories>
    <Category>
      <Code>E11</Code>
      <Description>E11 Category</Description>
    </Category>
    <Category>
      <Code>ECAT</Code>
      <Description>ECAT Category</Description>
    </Category>
    <Category>
      <Code>GJOB</Code>
      <Description>GJOB Category</Description>
    </Category>
  </Categories>

  ```

6. Replace `<Measures/>` in the experiment-configuration file with the following code:

    ```xml
    <Measures>
      <AgreementOnDecisionSM>
        <Code>AoD</Code>
      </AgreementOnDecisionSM>
      <XVBrSM>
        <Code>XVBr-0.5</Code>
        <Alpha>0.5</Alpha>
      </XVBrSM>
    </Measures>
    ```

7. Replace `<IFSsDir/>` in the experiment-configuration file with the directory where the *IFSs* are stored. For example: `<IFSsDir>/home/output/IFSMetrics/IFSs/</IFSsDir>`.

8. Replace `<ReferentScenario/>` in the experiment-configuration file with the following code:

    ```xml
    <ReferentScenario>
      <Code>R0</Code>
      <Description>R0</Description>
      <OppositesPercentage>0</OppositesPercentage>
    </ReferentScenario>

    ```
9.  Replace `<SimilaritiesFile/>` in the experiment-configuration file with the path of the file where the results of the comparison will be stored. For example: `<SimilaritiesFile>/home/output/similarities.csv</SimilaritiesFile>`.

10.  Replace `<ReferencesFile/>` in the experiment-configuration file with the path of the file where the references of the similarity measures used during the comparison process will be stored. For example: `<ReferencesFile>/home/output/references.xml</ReferencesFile>`.

11. Replace `<WorkingDir/>` in the experiment-configuration file with a directory where the log of a comparison process and other temporal files will be stored.

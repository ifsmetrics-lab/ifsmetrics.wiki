## IFSBuilder Tutorial

### How to configure the scenarios, categories and parameters that will be used during a building process
Through this tutorial, you will create a new *experiment-configuration file* which can be used by IFSBuilder to derive IFSs.

Each of the derived IFSs with this configuration will represent a collection of experience-based evaluations about the level to which newswire stories in the RCV1-v2 dataset belong to the categories `E11`, `ECAT`, `GJOB` according to the following scenarios:

- Scenario `R0`, which does not include opposite examples.
- Scenario `R25`, which includes 25% of opposite examples.
- Scenario `R50`, which includes 50% of opposite examples.
- Scenario `R75`, which includes 75% of opposite examples.
- Scenario `R100`, which includes 100% of opposite examples.

While the learning process in this configuration will use the first `13149` newswire stories from `lyrl2004_tokens_train.dat`,
the evaluation process will use the first `500` stories of each of the following files: `lyrl2004_tokens_test_pt0.dat`, `lyrl2004_tokens_test_pt1.dat`, `lyrl2004_tokens_test_pt2.dat` and `lyrl2004_tokens_test_pt3.dat`. The latter process will perform `50` evaluations in each evaluation batch.

The steps to create this experiment-configuration file are as follows:

1. Create a new file named `experiment-tutorial.xml` and paste the following code:
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <ExperimentConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <!-- IFSBuilder Params -->
  	<BuildingProcessParams>
  		<LearningParams/>
  		<EvaluationParams/>
  		<Scenarios/>
  		<Categories/>
  		<WorkingDir/>
  	</BuildingProcessParams>
    <!-- IFSComparer Params -->
    <ComparisonProcessParams/>
    <!-- IFSSimReporter Params -->
  	<ReportingProcessParams/>
  </ExperimentConfig>
  ```
2. Modify the next code according to the configuration of your system:
  ```xml
    <LearningParams>
        <!-- This is the number of newswire stories that will be used during the learning process -->
  			<nDocuments>13149</nDocuments>
        <!-- This is the path of the file containing the newswire stories that will be used during the learning process -->
  			<DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_train.dat</DocumentsFile>
        <!-- This is the path of the file containing the assigned categories -->
  			<DocumentCategoryRelationsFile>/home/datasets/RCV1/rcv1-v2.topics.qrels</DocumentCategoryRelationsFile>
        <!-- This is the path of `svm_learn`, which is part of *SVMLight* -->
  			<SVMLearningExecFile>/home/SVMLight/svm_learn</SVMLearningExecFile>
        <!-- This is the directory in which `svm_learn` will store the *SVMModels*-->
  			<SVMModelsDir>/home/output/IFSMetrics/SVMModels/</SVMModelsDir>
        <!-- This is the directory in which `svm_learn` will store the *SVMDocumentVectors*-->
  			<SVMDocumentVectorsDir>/home/output/IFSMetrics/SVMVectors/</SVMDocumentVectorsDir>
      </LearningParams>
  ```
3. Replace `<LearningParams/>` in `experiment-tutorial.xml` with the previous code.
4. Modify the next code according to the configuration of your system:

  ```xml
  <EvaluationParams>
      <Sources>
        <Source>
          <!-- This is an identifier of the source -->
          <Code>1</Code>
          <!-- This file contains newswire stories that will be used during the evaluation process -->
          <DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_test_pt0.dat</DocumentsFile>
          <!-- This is the number of newswire stories that will be used from this source -->
          <nDocuments>500</nDocuments>
        </Source>
        <Source>
          <!-- This is an identifier of the source -->
          <Code>2</Code>
          <!-- This file contains newswire stories that will be used during the evaluation process -->
          <DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_test_pt1.dat</DocumentsFile>
          <!-- This is the number of newswire stories that will be used from this source -->
          <nDocuments>500</nDocuments>
        </Source>
        <Source>
          <!-- This is an identifier of the source -->
          <Code>3</Code>
          <!-- This file contains newswire stories that will be used during the evaluation process -->
          <DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_test_pt2.dat</DocumentsFile>
          <!-- This is the number of newswire stories that will be used from this source -->
          <nDocuments>500</nDocuments>
        </Source>
        <Source>
          <!-- This is an identifier of the source -->
          <Code>4</Code>
          <!-- This file contains newswire stories that will be used during the evaluation process -->
          <DocumentsFile>/home/datasets/RCV1/lyrl2004_tokens_test_pt3.dat</DocumentsFile>
          <!-- This is the number of newswire stories that will be used from this source -->
          <nDocuments>500</nDocuments>
        </Source>
      </Sources>
      <!-- This is the directory where the *IFSs* will be stored-->
      <IFSsDir>/home/output/IFSMetrics/IFSs/</IFSsDir>
      <!-- This is the number of stories that will contain each evaluation batch -->
      <nDocumentsInBatch>50</nDocumentsInBatch>
      <!-- This is the directory where the *SVMDocumentVectors* will be stored-->
      <SVMDocumentVectorsDir>/home/output/IFSMetrics/SVMVectors/</SVMDocumentVectorsDir>
    </EvaluationParams>

  ```
5. Replace `<EvaluationParams/>` in `experiment-tutorial.xml` with the previous code.
6. Replace `<Scenarios/>` in `experiment-tutorial.xml` with the next code.

  ```xml
     <!-- The IFSs will be derived according to the following scenarios-->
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
7. Replace `<Categories/>` in `experiment-tutorial.xml` with the next code.

  ```xml
    <!-- These categories will be used during both the learning and the comparison processes. Each category will have an identifier (`Code`) and a description (`Description`). The identifiers of the categories are the given in RCV1-v2. -->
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

8. Replace `<WorkingDir/>` in `experiment-tutorial.xml` with a directory where the log of a building process and other temporal files will be stored.

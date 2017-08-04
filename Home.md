## Database Table definitions
CREATE TABLE `GeneAnnotation` (
  `gene` varchar(10) NOT NULL,
  `curation` varchar(5000) NOT NULL,
  `locked` tinyint(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`gene`)
);

CREATE TABLE `Samples` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `assay` varchar(45) DEFAULT NULL,
  `instrument` varchar(45) DEFAULT NULL,
  `lastName` varchar(45) DEFAULT NULL,
  `firstName` varchar(45) DEFAULT NULL,
  `orderNumber` varchar(45) DEFAULT NULL,
  `pathNumber` varchar(45) DEFAULT NULL,
  `tumorSource` varchar(200) DEFAULT NULL,
  `tumorPercent` varchar(45) DEFAULT NULL,
  `runID` varchar(45) DEFAULT NULL,
  `sampleID` varchar(45) DEFAULT NULL,
  `coverageID` varchar(45) DEFAULT NULL,
  `callerID` varchar(45) DEFAULT NULL,
  `runDate` date DEFAULT NULL,
  `note` varchar(200) DEFAULT NULL,
  `enteredBy` varchar(45) DEFAULT 'niyunyun',
  PRIMARY KEY (`ID`),
  KEY `id` (`ID`,`assay`,`instrument`)
);

CREATE TABLE `amplicon` (
  `sampleID` int(11) DEFAULT NULL,
  `assay` varchar(45) DEFAULT NULL,
  `ampliconName` varchar(300) DEFAULT NULL,
  `ampliconCov` int(11) DEFAULT NULL,
  UNIQUE KEY `uniq` (`sampleID`,`ampliconName`),
  KEY `id` (`sampleID`)
);

CREATE TABLE `ampliconCount` (
  `sampleID` int(11) DEFAULT NULL,
  `totalAmplicon` int(11) DEFAULT NULL,
  `failedAmplicon` int(11) DEFAULT NULL
);

CREATE TABLE `annotation` (
  `chr` varchar(10) DEFAULT NULL,
  `pos` int(11) DEFAULT NULL,
  `ref` varchar(45) DEFAULT NULL,
  `alt` varchar(45) DEFAULT NULL,
  `classification` varchar(45) DEFAULT NULL,
  `curation` varchar(5000) DEFAULT NULL,
  `somatic` varchar(45) DEFAULT NULL,
  `updateStat` varchar(100) DEFAULT NULL,
  `status` varchar(45) DEFAULT NULL,
  UNIQUE KEY `uniq` (`chr`,`pos`,`ref`,`alt`),
  KEY `index` (`chr`,`pos`,`ref`,`alt`)
);

CREATE TABLE `assays` (
  `assay` varchar(45) DEFAULT NULL,
  `instrument` varchar(45) DEFAULT NULL
);

CREATE TABLE `clinvar` (
  `chr` varchar(45) DEFAULT NULL,
  `pos` int(11) DEFAULT NULL,
  `id` varchar(200) DEFAULT NULL,
  `ref` varchar(45) DEFAULT NULL,
  `alt` varchar(45) DEFAULT NULL,
  `origin` varchar(200) DEFAULT NULL,
  `clinicalAllele` varchar(200) DEFAULT NULL,
  `clinicalSig` varchar(200) DEFAULT NULL,
  `clinicalAcc` varchar(200) DEFAULT NULL,
  KEY `index` (`chr`,`pos`,`ref`,`alt`)
);

CREATE TABLE `cosmic` (
  `chr` varchar(45) DEFAULT NULL,
  `pos` int(11) DEFAULT NULL,
  `cosmicID` varchar(300) DEFAULT NULL,
  `ref` varchar(45) DEFAULT NULL,
  `alt` varchar(45) DEFAULT NULL,
  KEY `chr` (`chr`)
);

CREATE TABLE `cosmicV72` (
  `chr` varchar(45) DEFAULT NULL,
  `pos` int(11) DEFAULT NULL,
  `cosmicID` varchar(300) DEFAULT NULL,
  `ref` varchar(45) DEFAULT NULL,
  `alt` varchar(45) DEFAULT NULL,
  KEY `index` (`chr`,`pos`,`ref`,`alt`)
);

CREATE TABLE `data` (
  `sampleID` int(11) DEFAULT NULL,
  `reported` tinyint(2) DEFAULT '0',
  `gene` varchar(45) DEFAULT NULL,
  `exons` varchar(45) DEFAULT NULL,
  `chr` varchar(45) DEFAULT NULL,
  `pos` int(11) DEFAULT NULL,
  `ref` varchar(45) DEFAULT NULL,
  `alt` varchar(45) DEFAULT NULL,
  `type` varchar(45) DEFAULT NULL,
  `genotype` varchar(45) DEFAULT NULL,
  `quality` int(11) DEFAULT NULL,
  `altFreq` float DEFAULT NULL,
  `readDP` int(11) DEFAULT NULL,
  `altReadDP` int(11) DEFAULT NULL,
  `Consequence` varchar(45) DEFAULT NULL,
  `Sift` varchar(45) DEFAULT NULL,
  `PolyPhen` varchar(45) DEFAULT NULL,
  `HGVSc` varchar(45) DEFAULT NULL,
  `HGVSp` varchar(45) DEFAULT NULL,
  `dbSNPID` varchar(200) DEFAULT NULL,
  `pubmed` varchar(2048) DEFAULT NULL,
  `assay` varchar(45) DEFAULT NULL,
  KEY `id` (`sampleID`),
  KEY `coordinate` (`chr`,`pos`,`ref`,`alt`)
);

CREATE TABLE `g1000` (
  `chr` varchar(45) DEFAULT NULL,
  `pos` int(11) DEFAULT NULL,
  `ID` varchar(45) DEFAULT NULL,
  `ref` varchar(45) DEFAULT NULL,
  `alt` varchar(45) DEFAULT NULL,
  `altCount` varchar(45) DEFAULT NULL,
  `totalCount` varchar(45) DEFAULT NULL,
  `altGlobalFreq` varchar(45) DEFAULT NULL,
  `americanFreq` varchar(45) DEFAULT NULL,
  `asianFreq` varchar(45) DEFAULT NULL,
  `afrFreq` varchar(45) DEFAULT NULL,
  `eurFreq` varchar(45) DEFAULT NULL,
  KEY `index` (`chr`,`pos`,`ref`,`alt`)
);

## JAR Installation
1. Copy config/config-sample.ini into config/config.ini
2. Customize config.ini with the parameters specific to your local environment
3. Build the Java source files into a JAR file. Be sure to include config/config.ini in the JAR.

## Linux Files setup
1. Setup your file structure to match that indicated by the constructCommandArray() method in hmvv/io/SampleEnterCommands.java.
2. The .txt files are produced by bash pipeline scripts (not yet uploaded to github). More information will be provided at a later date.

There are a few things we need to prepare datasets for their publication on COD:

### Summary
There are a few things to consider, e.g. metadata, documentation, file transfer/protocol. Details are given below and can of course be discussed with the CERN Open Data team. For each release, we also need to decide the kind of collection or visualization that is needed or might be helpful. Most important is to keep in mind that the releases are public and hence the audience is widespread - from laymen, citizen scientists, students to experts. 

### Metadata

Practically, this means that for each record we need some basic metadata. This is also needed to register a DOI for the dataset/materials:

Basic metadata:
- Record title
- Record description text: e.g. http://opendata.cern.ch/record/328 (you also see other metadata fields that were added - "semantics"), http://opendata.cern.ch/record/233, http://opendata.cern.ch/record/462 (code example)
- Authors: normally, the author for all such records is the collaboration, so in this case "LHCb collaboration" or alternatives, depending on your policy
- Year of production
-  File characteristics: the number of files, the number of events, and total size in bytes (e.g.http://opendata.cern.ch/record/8 under "Characterictics"
- Run number

More documentation:
- Methodology statement: a statement regarding the data selection process (e.g. http://opendata.cern.ch/record/3 under "How were these data selected?")
- Validation statement: a statement regarding the data validation process (e.g. see the section "How were these data validated?" in the same record as above)
- Usage/access statement: a statement explaining how the data can be used/accessed (e.g. http://opendata.cern.ch/record/322 under "How can you use these data?")
- Any issues and limitations (if applicable)
- Licensing/Waiver: We commonly use the Creative Commons Public Domain dedication, https://creativecommons.org/publicdomain/zero/1.0/

### Protocol details
0. We need to upload files to EOSPUBLIC's upload area. We will need to grant the submitter the permission to do that.

1. Please transfer your datasets, notebooks, and any other material for
  news records there.


2. Then we also need to muse about finding an appropriate final directory
  structure for these files. 

  We could use (LHCb as an example):

     /eos/opendata/lhcb/AnalysisExercise/MatterAntimatter2017/datasets/...
     /eos/opendata/lhcb/AnalysisExercise/MatterAntimatter2017/notebooks/...
     /eos/opendata/lhcb/AnalysisExercise/MatterAntimatter2017/documentation/...

  Ideally, the chosen directory structure should be flexible enough so
  that it could accommodate other possible future examples, or future
  versions of this very example with more data, etc.

  Note that you can also see what we've been doing with other
  experiments for inspiration, for example latest ATLAS outreach
  release:

     $ export EOS_MGM_URL=root://eospublic.cern.ch
     $ eos ls -1 /eos/opendata/atlas/OutreachDatasets/2016-07-29/
     Data
     MC
     SW
     VM

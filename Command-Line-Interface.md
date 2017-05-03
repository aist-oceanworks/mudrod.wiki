As MUDROD needs at least two types of data (i.e., web logs and metadata) to work, it offers four commands to perform different tasks.

## Commands
+ Log ingest command `-dataDir pathToData -l`. This command can ingest, preprocess, and process all your HTTP and FTP logs. Just run this command if you have some new web logs. Please note that HTTP and FTP logs have to be stored in separate subfolders of the dataDir. Please refer to https://github.com/mudrod/mudrod/blob/master/core/src/main/resources/config.xml#L27 for details.
+ Metadata ingest command `-dataDir pathToData -m`. This command can ingest, preprocess, and process all your metadata (in JSON format for now). Just run this command if you need to update the metadata. Internally, it creates a subfolder under dataDir and downloads metadata using the PO.DAAC web services. Please note that you don't need to empty the ES as it does so automatically to make your life easier. The subfolder name is "RawMetadata" by default. You can change it from here: https://github.com/mudrod/mudrod/blob/master/core/src/main/resources/config.xml#L47
+ Full ingest command `-dataDir pathToData -f`. It ingests both web logs and metadata, so basically a combination of the above two. Please think twice before using this as you need to avoid log ingest, which takes relatively long time.
+ Processing command `-dataDir pathToData -p`. It assumes the DataDir contains all of the processed/intermediate results. This is only for the developers. Sometimes we only want to set up a local environment.

## Workflow
+ **for brand new tngestion tasks**: Just run `-dataDir pathToData -f`. Make sure you have logs in place as MUDROD doesn't support automatic log downloading right now.
+ **for incremental/update ingestion tasks**: Run `-dataDir pathToData -l` if you want to ingest new web logs, or run `-dataDir pathToData -m` if you want to update the metadata.
+ **developers**: Run `-dataDir pathToData -p` to quickly set up a system environment.

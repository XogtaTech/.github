# Artio, the data platform from XogtaTech

Artio moves regulated records from mainframes, databases, files and streams to the lakehouse, and protects them before they touch a disk: card numbers become tokens, and each person's identity is encrypted under a key of their own. You run it yourself, on premises or in your own cloud accounts.

**[Start here: the Artio repository](https://github.com/XogtaTech/artio)** · [Try it on one machine](https://github.com/XogtaTech/artio#run-the-demo) · [Latest release](https://github.com/XogtaTech/artio/releases/latest) · [xogtatech.com](https://xogtatech.com)

## Architecture

<a href="https://github.com/XogtaTech/artio#architecture"><img src="https://raw.githubusercontent.com/XogtaTech/artio/main/assets/architecture.svg" alt="Rows stream from sources on premises through artio-extract, which swaps card numbers for tokens through Artio Custody and encrypts identities through Artio Keyring, so only tokens and ciphertext cross to the Iceberg lakehouse. artio-etl transforms on one machine, or the same pipeline runs on Spark at scale. Artio Orchestra schedules every job, and each run records lineage, metrics and evidence." width="100%"></a>

- **Extract and protect in one step.** `artio-extract` streams rows from the source and protects them in flight. Nothing is staged in the clear, and if a vault cannot be reached, the run stops rather than write a plain value.
- **Two vaults, two jobs.** Artio Custody keeps card numbers and hands out random tokens that still join. Artio Keyring keeps a key for each person; destroying that key makes the person's data unreadable in every copy, without rewriting a file. Earlier backups of the key store still hold the key until they are dropped.
- **Only tokens and ciphertext cross.** They land in Apache Iceberg tables, on AWS, Google Cloud, Azure or on premises.
- **Transform on one machine, or on Spark.** A pipeline is a document. `artio-etl` runs it as one Go binary; the PySpark engine runs the same document when you need to scale.
- **Every run on the record.** Artio Orchestra schedules the jobs, and each run records its lineage, its metrics and its evidence.

The numbers in the drawing are explained in [Artio's README](https://github.com/XogtaTech/artio#architecture).

## The parts

| Repository | What it is |
|---|---|
| **[artio](https://github.com/XogtaTech/artio)** | The platform: start here. Every part at its release, the demo, and the releases |
| [artio-ingest](https://github.com/XogtaTech/artio-ingest) | Extract, protect and load: databases, files, change streams and mainframe data into Iceberg |
| [artio-custody](https://github.com/XogtaTech/artio-custody) | The card vault: tokens for card numbers, in batches |
| [artio-keyring](https://github.com/XogtaTech/artio-keyring) | One key per person, and erasure by destroying it |
| [artio-etl](https://github.com/XogtaTech/artio-etl) | Transforms on one machine, with a PySpark engine for the same pipelines |
| [artio-orchestra](https://github.com/XogtaTech/artio-orchestra) | One control plane for every schedule |
| [artio-dr](https://github.com/XogtaTech/artio-dr) | Disaster recovery for Hadoop and Iceberg lakes |
| [artio-connect](https://github.com/XogtaTech/artio-connect) | The contract for a source connector of your own; [SAP HANA](https://github.com/XogtaTech/artio-hana) and [MongoDB](https://github.com/XogtaTech/artio-connector-mongodb) are built on it |
| [mainframeconv](https://github.com/XogtaTech/mainframeconv), [gomainframe](https://github.com/XogtaTech/gomainframe) | EBCDIC and COBOL copybooks to Parquet: a command and a Go library |

Pilots, licences and questions: **contact@xogtatech.com**. A security finding: **security@xogtatech.com**.

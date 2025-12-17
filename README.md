# FileSlicer

### Overview
FileSlicer is a specialized PowerShell engineering solution designed to accelerate the triage and analysis of Windows forensic artifacts. It provides a unified interface for parsing, querying, and pivoting through critical NTFS file system datasets, specifically the Master File Table ($MFT), the USN Journal ($J), and Prefetch memory artifacts.

This tool was engineered to replace manual CSV filtering with a structured, query-driven workflow, allowing analysts to slice through high-volume data sets and isolate indicators of compromise (IOCs) with precision.

### Philosophy and Purpose
In modern Incident Response (IR), analysts often rely on Black Box EDR alerts or cumbersome GUI-based forensic suites that obscure the raw data. FileSlicer was built on the philosophy that effective threat hunting requires direct interaction with the file system history.

The purpose of this tool is to bridge the gap between raw data extraction (via tools like MFTECmd or PECmd) and actionable intelligence. By automating the sorting, grouping, and searching of artifact exports, FileSlicer reduces the Time to Evidence for analysts investigating host compromises, ransomware deployment, or persistence mechanisms.

### Core Capabilities

FileSlicer ingests processed artifact data (CSV or Text) and offers seven distinct analysis vectors:

1. **Executable Frequency Analysis**
   Identifies high-volume executables across the file system. In a compromise scenario, this helps identify legitimate admin tools being abused or noisy malware droppers.

2. **Global Executable Inventory**
   Generates a comprehensive list of every executable present in the artifact set, including timestamps and parent paths. This is critical for spotting binaries running from non-standard directories (e.g., AppData, Temp).

3. **Extension Statistics**
   Aggregates file extensions to establish a baseline of file activity. Sudden spikes in specific extensions can indicate mass encryption (ransomware) or data staging (exfiltration).

4. **File Creation Events ($J)**
   Isolates FileCreate events within the USN Journal. This allows analysts to reconstruct the exact timeline of a dropper or payload delivery.

5. **File Deletion Events ($J)**
   Tracks FileDelete operations to identify evidence wiping, anti-forensics, or the cleanup phase of an attack lifecycle.

6. **File Rename Operations ($J)**
   Highlights FileRename events, a behavioral indicator often associated with ransomware (renaming files to encrypted extensions) or adversaries moving tools to hide their presence.

7. **Targeted String Hunting**
   A search module that recursively hunts for specific keywords (IPs, filenames, extensions) across the selected dataset, useful for verifying specific threat intelligence indicators.

### Supported Artifacts

* **Master File Table ($MFT)**
  The database of every file on an NTFS volume. FileSlicer parses MFT CSV exports to reveal file metadata, timestamps, and parent-child relationships.

* **USN Journal ($J)**
  A log of changes made to the NTFS volume. FileSlicer utilizes this to track the action (Create, Delete, Rename) rather than just the file existence, providing a historical narrative of file system activity.

* **Prefetch**
  Memory management artifacts that prove execution occurred. FileSlicer parses Prefetch text exports to validate if a suspicious binary was actually run by a user or service.

### Usage

**Prerequisites**
* Windows PowerShell 5.1 or Core.
* Processed artifact exports (CSV for MFT/$J, Text for Prefetch). Note: This tool analyzes the exports from parsers like Eric Zimmerman's EZTools, not the raw binary files themselves.

**Execution**
1. Launch PowerShell as Administrator.
2. Navigate to the script directory.
3. Run the script: `.\FileSlicer.ps1`
4. Select the artifact type (MFT, Journal, or Prefetch).
5. Input the file path to your CSV or Text export.
6. Select the desired analysis module from the menu.

### Engineering Notes
* **Author:** Maxwell Skinner
* **Version:** 1.0 (Public Release)
* **Language:** PowerShell
* **Dependencies:** None (Native PowerShell modules)

Future iterations will include advanced logic for time-based filtering and automated anomaly detection.

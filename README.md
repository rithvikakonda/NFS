# Network File System (NFS) Implementation

## Overview
This project implements a fully functional Network File System (NFS) with a client-server architecture. The system consists of three major components:
- **Clients**: Request and interact with the NFS, performing operations like reading, writing, deleting, streaming, and listing files.
- **Naming Server (NM)**: Acts as a central coordinator, managing the directory structure, locating files, and facilitating communication between clients and storage servers.
- **Storage Servers (SS)**: Handle physical file storage and execute operations requested by the NM and clients.

## Implemented Functionalities

### 1. Naming and Storage Servers
#### 1.1 Initialization
- **Naming Server Initialization**: The NM is initialized as the central entity managing file paths and storage servers.
- **Dynamic IP and Port Allocation**: IP and port are not hardcoded, allowing the NM to inform storage servers and clients dynamically.
- **Storage Server Initialization**: Each SS registers with the NM by providing:
  - IP address
  - NM connection port
  - Client connection port
  - List of accessible paths
- **Multiple Storage Servers**: Additional SS instances can be initialized dynamically and registered with the NM.
- **Client Requests Handling**: The NM starts accepting client requests once all SSs are registered.

#### 1.2 Storage Server Functionalities
- **Dynamic Storage Server Addition**: New SSs can register with the NM at runtime.
- **Commands Issued by NM to SSs**:
  - Create empty files/directories
  - Delete files/directories
  - Copy files/directories between SSs
- **Client Interactions via SSs**:
  - Read files
  - Write files
  - Retrieve file size and permissions
  - Stream audio files in binary format for playback
- **Efficient Client-SS Communication**: NM provides the correct SS details to clients for direct communication.

#### 1.3 Naming Server Functionalities
- **Storage Server Data Management**: NM maintains a registry of all SSs and their accessible paths.
- **Client Task Feedback**: NM provides real-time acknowledgments and status updates to clients.

### 2. Client Functionalities
#### 2.1 File Operations
- **Path Resolution**: NM determines the correct SS for a requested file.
- **Supported Commands**:
  - `READ <path>`: Retrieve file contents.
  - `WRITE <path>`: Modify file contents.
  - `INFO <path>`: Retrieve file metadata (size, permissions, timestamps).
  - `STREAM <path>`: Stream audio files directly.
  - `CREATE <path> <name>`: Create new files or directories.
  - `DELETE <path>`: Remove files or directories.
  - `COPY <source> <dest>`: Copy files/directories between SSs.
  - `LIST`: Retrieve all accessible paths.

#### 2.2 Copying Files Between SSs
- NM validates source and destination paths and coordinates the transfer between SSs.
- Upon successful completion, NM acknowledges the client.

### 3. Additional Features
#### 3.1 Asynchronous and Synchronous Writing
- **Asynchronous Writing**: Large writes are buffered and periodically flushed to disk.
- **Immediate Acknowledgment**: SS acknowledges the client immediately upon receiving data.
- **Failure Handling**: If SS fails during an asynchronous write, NM informs the client.
- **Priority Writes**: Clients can specify synchronous writes for critical operations.

#### 3.2 Multiple Clients
- **Concurrent Client Support**: NM can handle multiple simultaneous client requests.
- **Efficient Processing**: NM does not block while processing operations.
- **Concurrent Reads**: Multiple clients can read the same file simultaneously.
- **Exclusive Writes**: Only one client can write to a file at a time.

#### 3.3 Error Handling
- **Defined Error Codes**: Clear and descriptive error codes are returned for issues such as:
  - File not found
  - File being modified by another client
  - Storage Server unavailable

#### 3.4 Optimized Search in NM
- **Efficient Search Structures**: Implemented Tries and Hashmaps for faster file lookups.
- **LRU Caching**: Frequently accessed paths are cached to improve response times.

#### 3.5 Data Backup and Recovery
- **Failure Detection**: NM detects SS failures and reroutes client requests to backups.
- **Replication Strategy**: Files are replicated across at least two SSs (if available).
- **Asynchronous Duplication**: Writes are asynchronously propagated to backup SSs.

#### 3.6 Redundancy (Bonus)
- **Storage Server Recovery**: When an SS comes back online, it resynchronizes with its backup data.

#### 3.7 Logging and Bookkeeping
- **Request Logging**: NM logs all client and SS interactions for debugging and monitoring.
- **IP & Port Tracking**: Every communication event is recorded with IP and port details.

## Conclusion
This implementation provides a robust and scalable Network File System, supporting dynamic storage servers, efficient client interactions, fault tolerance, and optimized search operations. The system ensures reliability through replication, asynchronous writes, and intelligent error handling, making it a practical solution for distributed file storage needs.

















Instructions:

RUN BACKUP SERVER
- "COMMANDLINE ARGS : <port_where_it_must_run> <backup_directory>" when compiling and running backup.c

NAMING SERVER
- Compile and execute naming_server.c
CLIENT

- Compile and execute NSIP, NSPort, C

STORAGE SERVER
- After compiling in command-line args : NS IP, NS PORT, CLIENT_PORT, BACKUP IP, BACKUP PORT,backup_dest_path, accessible paths

Assumptions
- Each backup session is associated with a unique storage server (SS) ID and Backups are timestamped and organized hierarchically
- The server will recursively create subdirectories as needed during backup
STORAGE SERVER INFO :
storage server information is stored in structs , where i have used HASH TABLES which decreases the time complexity in finding the paths



--> File Server with READ, WRITE, APPEND, and INFO Commands


This program implements a file server that supports basic file operations such as READ, WRITE, APPEND, and INFO. The server communicates with a client using a socket connection. It handles files and directories, providing both synchronous and asynchronous options for writing data.
Features

READ
        For files: Reads the file's contents and sends them to the client.
        For directories: Lists all entries in the directory and sends them to the client.

WRITE : Writes data to a file. Supports synchronous and asynchronous modes based on the data size or the --SYNC flag in the request.

APPEND : Appends data to the end of an existing file.

INFO : Provides detailed information about a file, including its size and permissions.
Error Handling :  Reports errors such as attempting unsupported operations on directories or failing to open files.

Command Details
READ
Command: READ <filename>
    Description: Reads the contents of the specified file or lists the contents if the path points to a directory.
    Error Cases:
        File or directory does not exist.
        Permission issues.
WRITE
    Command: WRITE <filename> <data> [--SYNC]
    Description: Writes the specified data to the file.
        If --SYNC is specified or data size is below a threshold, performs synchronous writing.
        Otherwise, asynchronous writing is used, and an acknowledgment is sent immediately to the client.
    Error Cases:
        Attempting to write to a directory.
        File cannot be opened for writing.
APPEND
    Command: APPEND <filename> <data>
    Description: Appends the given data to the file.
    Error Cases:
        Attempting to append to a directory.
        File cannot be opened for appending.
INFO
    Command: INFO <filename>
    Description: Retrieves information about the file, such as size and permissions.

Create command : it is used to create a file or folder in the storage server containing the path 

CREATE <path> <name> F/D   

The flag F/D indicates whether it is a file or directory

the handle_create_command function in the storage server is responsible for the create operation

assumptions:
1.the name of file/directory doesnt contain space
2.this command deals with only absolute paths

Delete command : it is used to delete a file/folder whose path is given

the handle_delete_command function in the storage server is responsible for delete operation
DELETE <path>
1.this command deals with only absolute paths



1) Assumed , Asynchronous threshold to be 1024
2) im using enum for error codes , error codes are there for most of types of errors
3) To clear log file , press Ctrl+C
4) if a write is not asynchronous then it is synchronous
5) for asynchronous wite i have these functions : (i) in storage server i have async_write_task to do async write then i have send_completion_ack_to_ns to send async write completion ack to ns (ii) in naming server i have , notify_client_of_completion to notify respective client of their async write completion


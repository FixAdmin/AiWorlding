# Data Storage

The Storage tab shows the app data folder path and manages saved Benchmark Lab records.

<a name="section-settings-storage-concept"></a>

## Storage shows your data folder and Benchmark Lab records

The Storage tab shows the data directory path for the current installation and tools for managing captured Benchmark Lab prompts. The path helps you locate app files, while cleanup deletes only unused measurement records and leaves chats and cards untouched.

<a name="section-settings-storage-location"></a>

## Open the data folder

1. Open **Settings → Storage** on a platform that supports local storage management.
2. Inspect the app data folder path.
3. Click Open folder to open that directory in your system file explorer.

The standard installation uses a folder named `com.aiworlding.app`. On Windows it is under `%APPDATA%`, on macOS under `~/Library/Application Support`, and on Linux under `$XDG_DATA_HOME` (usually `~/.local/share`). Storage shows the path for your installation. To back up your data, open the folder from Storage, quit AIWORLDING and copy the entire folder. `data/aiworlding.db` holds the library and chats, `media/blobs` holds media originals, and `logs/` holds logs. On the new computer, find the path in Storage, quit the app, set its current folder aside and put the backup in its place. Add your keys again under Settings → API.

<a name="section-settings-storage-benchmark"></a>

## Stop capture or clear unused records

Under Benchmark data, Save benchmark data turns capturing new prompts for future comparisons on or off. Nearby are the total record count, storage size, unused share, and Clear unused data; recording affects only capturing new samples, while access to Benchmark Lab and existing tests stays unchanged.

Cleanup asks for confirmation, runs in the background with a counter of deleted records out of the total, and can be cancelled with Cancel.

> **Cleanup deletes measurement data**
>
> Check the storage size before confirming cleanup. Protected test cases stay intact; click Cancel if you need to stop cleanup.

<a name="section-settings-storage-errors"></a>

## Monitor cleanup progress

The background task card shows how many records have been deleted and their total size, and closing Storage does not interrupt the job. If cleanup fails, read the error on the task card and check free disk space and permissions for the data folder.

## See also

- [Benchmark Lab](benchmarks.md)

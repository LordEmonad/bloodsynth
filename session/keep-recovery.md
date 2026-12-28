# Recover a Keep without replacing it

Run `target/bloodsynth keeps list DIR` first. The report shows the current revision, available takes and pending filenames. Use that current revision as the head. Use a new request ID for each different action, and reuse the same ID and arguments when retrying a lost response.

## Relink a moved recording

Suppose the archive is at revision 8, take 3 is a linked Source or Shape print, and the original recording moved. Work with a backup if you need to retain compatibility with an earlier developer build.

```sh
target/bloodsynth keeps relink DIR restore-3 8 3 /Volumes/Field/chair.wav
target/bloodsynth keeps verify DIR 9
target/bloodsynth keeps export DIR 9 recovered.wav
```

Relink requires the exact bytes of the versioned source. A re-encoded file with the same sound or a change outside the active trim fails. The studio also reconstructs the entire retained stereo Print, including hidden handles, and compares it with the stored audio. An explicit gap, unsupported recipe, ordinary audio-only Take or unverified replacement cannot be relinked.

The command appends a new Save with its own copy of the Print and the unchanged recipe. The old take and its path stay intact. The copy inherits the active handles at the time of the transaction. Later edits to the original or its copy are independent. The current reader uses the existing Save target field to identify the parent. Older readers that require every Save target to be zero stop at the new revision. No previous archive bytes change.

## Rescue a pending Print

```sh
target/bloodsynth keeps list DIR
target/bloodsynth keeps retry DIR PENDING_FILE
```

Use the exact leaf reported by list. A complete stage whose parent is still current can commit through retry. If another commit has advanced the archive, first list it again. For example, with a current head of 11, recover a stale complete Save as a separate audio-only take with this command.

```sh
target/bloodsynth keeps salvage DIR rescue-12 11 PENDING_FILE
target/bloodsynth keeps export DIR 12 rescued.wav
```

Salvage checks the original header, Print digest and historical parent. It preserves the original start and any recorded gap, discards stale replay state and external references, and leaves the pending file untouched. The old attempt remains visible in the pending list. Reuse the exact request to avoid a second recovery copy. Partial writes, stale trims, undo operations, linked copies and broken parent chains cannot be salvaged. The digests identify corruption and cannot authenticate an untrusted archive.

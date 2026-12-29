# NxExtractor — Linux experimental fork

An experimental fork of NxExtractor with raw RomFS storage export
and stricter integrity checking.

## Changes

- Native Linux builds using Avalonia.
- LibHac ErrorOnInvalid integrity checking.
- Raw RomFS image export.
- SHA-256 export receipts.
- Automated Linux builds and experimental releases.

## Download

https://github.com/patchint/NxExtractor/releases

## Installation

    sha256sum -c nxextractor-linux-x86_64.tar.gz.sha256
    tar -xzf nxextractor-linux-x86_64.tar.gz
    cd nxextractor
    ./NxExtractor

## Export receipts

Raw storage exports are accompanied by a verification JSON file
containing the backend, integrity mode, size and SHA-256 digest.

The receipt allows subsequent integrity checks but is not a
cryptographic signature or independent proof of authenticity.

Only use legally obtained local source files.

## Build from source

Requires the .NET 8 SDK.

    dotnet publish macos/NxExtractor.Mac.csproj \
      -c Release \
      -r linux-x64 \
      --self-contained true

## Credits

Based on siriusgoldsmith/NxExtractor and its contributors.

Original upstream license and copyright notices are preserved.

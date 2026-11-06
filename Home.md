# rng-passwd

**rng-passwd** - Generate pattern-based passwords using dictionary words

## Description

**rng-passwd** is a shell script designed to generate readable, pattern-based passwords.
It retrieves words from a system dictionary (or fetches a fallback word list via HTTP if a local dictionary is unavailable)
and assembles them according to a user-defined structure composed of words, numbers, and custom separators.

If options are omitted when run interactively, the script prompts the user for generation parameters at runtime.

## Installation

Clone the repository,
ensure `main.sh` is executable by running
`chmod u+x ./main.sh`.

## Synopsis

> [!NOTE]
>
> All user interface prompts and debug log messages are directed to stderr,
> allowing generated password outputs sent to stdout to be safely redirected or piped.

- `genpass [-s SEPARATOR] [-m MIN] [-M MAX] [-c CAPITALS] [-a AMOUNT] [-p PATTERN] [-v]`
  - **-s** *SEPARATOR*
    Character or string used as a separator between elements in the generated output.
    Default is `-`.
  - **-m** *MIN*
    Minimum word length constraint. Accepts positive integers.
    Default is `4`.
  - **-M** *MAX*
    Maximum word length constraint. Accepts positive integers.
    Default is `8`.
  - **-c** *CAPITALS*
    Whether to capitalize the first letter of each pulled word.
    Accepts `y` or `n`.
    Default is `y`.
  - **-a** *AMOUNT*
    Number of passwords to generate. Accepts positive integers.
    Default is `1`.
  - **-p** *PATTERN*
    The pattern string defining how each password is constructed.
    The pattern sequence processes individual characters:

    - `w`, `W`: Replaced by a random word matching length constraints.
    - `n`, `N`: Replaced by a single random digit (0-9).
    - `s`, `S`: Replaced by the chosen *separator*.

    Unrecognized characters are ignored with a warning log.
    Default pattern is `wnswnswn`.
  - **-v**
    Enable verbose mode.
    Displays additional logging details
    (i.e. words dropped for not meeting length constraints)

## Exit Codes

| Code | Meaning |
| ------ | --------- |
| 0 | Successful execution |
| 1 | Failed to download the fallback dictionary file |
| 2 | Invalid CLI argument provided, or failed to fetch a word from the dictionary |
| 3 | Non-interactive session missing a local dictionary where user consent for download cannot be obtained |
| 4 | Exceeded 250 cycles while searching for a word within length constraints |
| 69 | Required library is not present |

## Files

- `/usr/share/dict/*`
  Default location checked for local system dictionaries.

- `en_US-dict.txt`
  Fallback dictionary file saved in the CWD if downloaded from remote source.

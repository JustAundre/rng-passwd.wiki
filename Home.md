# rng-passwd

**rng-passwd** - Generate pattern-based passwords using dictionary words

## Description

**rng-passwd** is a shell script designed to generate readable, pattern-based passwords.
It retrieves words from a system dictionary (or fetches a fallback word list via HTTP if a local dictionary is unavailable)
and assembles them according to a user-defined structure composed of words, numbers, and custom separators.

If options are omitted when run interactively, the script prompts the user for generation parameters at runtime.

## Installation

Place `genpass.sh` in your PATH or run directly from its location--ensure it is executable.

```bash
chmod +x genpass.sh
./genpass.sh [options]
```

## Notes

All user interface prompts and debug log messages are directed to stderr,
allowing generated password outputs sent to stdout to be safely redirected or piped.

## Synopsis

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
| 69 | Required library directory (`../lib/`) does not exist |

## Files

* `/usr/share/dict/*`
    Default location checked for local system dictionaries.

* `en_US-dict.txt`
    Fallback dictionary file saved in the CWD if downloaded from remote source.

## Usage Examples

### Basic Usage

Generate a single password with default settings:

```bash
./genpass.sh
```

### Custom Separator

Generate passwords with a custom separator:

```bash
./genpass.sh -s '_'
```

### Multiple Passwords

Generate five passwords at once:

```bash
./genpass.sh -a 5
```

### Custom Pattern

Generate passwords with a custom pattern (word-number-separator-word-number):

```bash
./genpass.sh -p 'wnswn'
```

### Combined Example

Generate two passwords with custom separator, word length, and pattern:

```bash
./genpass.sh -s '-|-' -m 1 -M 5 -c yes -a 2 -p wnsnw
```

Expected output:

```
Generated password(s):
Rip1-|-1Dozen
Fotos6-|-0Clara
```

### Verbose Output

Enable verbose mode to see detailed processing:

```bash
./genpass.sh -v
```

## Use Cases

* **Memorable Passphrases**: Generate human-readable passwords that are easier to remember than random character strings
* **Password Manager Seeding**: Create base passwords to import into password managers
* **Multiple Account Setup**: Quickly generate a batch of unique passwords
* **Custom Security Requirements**: Adjust length, separators, and patterns to match specific requirements

## Technical Details

### Dictionary Sourcing

Genpass follows this priority order when locating a dictionary:

1. System dictionaries in `/usr/share/dict/` (Linux/Unix standard location)
2. Fallback download from remote HTTP source if no local dictionary exists
3. Cached `en_US-dict.txt` in current working directory

### Word Selection Algorithm

Words are randomly selected from the dictionary and validated against:

* Minimum length constraint (`-m`)
* Maximum length constraint (`-M`)
* Non-empty/valid entry checks

If a word fails validation, the script retries up to 250 times before failing with exit code 4.

### Pattern Processing

Pattern characters are processed left-to-right:

* `w`: Inserts a random word with optional capitalization
* `n`: Inserts a random digit (0-9)
* `s`: Inserts the specified separator
* Other characters: Logged as warnings and skipped

### Output Redirection

Genpass is designed to work in pipelines. All diagnostic messages go to stderr, so you can safely redirect stdout:

```bash
./genpass.sh > password.txt
./genpass.sh | xclip  # Copy to clipboard on Linux
```

## Troubleshooting

### No dictionaries found

If you see error code 1 or 3, ensure either:

* A system dictionary exists at `/usr/share/dict/`
* You have internet connectivity for fallback download
* You have write permissions in the current directory

### Word selection timeout

Exit code 4 indicates the script cycled 250 times without finding a valid word. Try:

* Loosening word length constraints (`-m` and `-M`)
* Using a larger dictionary

### Invalid arguments

Exit code 2 means your CLI arguments are malformed. Check:

* Numeric values for `-m`, `-M`, `-a` are positive integers
* `-c` accepts only `y` or `n`
* Pattern string `-p` contains only valid characters (`w`, `n`, `s`)

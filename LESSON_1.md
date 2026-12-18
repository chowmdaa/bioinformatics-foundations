# Bioinformatics Lesson 1: Reading a FASTA file like a biologist

Md, we start with your own AIRE files, the same ones from your Mercor practice zip. No new download needed. This lesson takes about 15 minutes.

## The idea in one line

A FASTA file is just two things: a name line that starts with `>`, and the sequence lines under it. Everything in bioinformatics starts by reading those two things correctly and asking simple questions before any fancy analysis.

## Four questions to ask every sequence

1. **How long is it?** Length tells you if the file is complete. A coding sequence that lost one base will be one base shorter, and that one base can shift every codon after it.
2. **Does the length divide by 3?** A true coding sequence reads in codons, so its length should divide by 3 with nothing left over. If it does not, something is wrong or the file also contains flanking sequence outside the coding part.
3. **What is the GC content?** GC rich sequences behave differently in PCR and sequencing. AIRE is GC rich, around 68 percent, so you should expect primer design to need care.
4. **Does it start and stop properly?** A coding sequence should start with ATG and end with a stop codon, TAA, TAG or TGA. A construct file may not, because it can carry extra bases before and after the coding part. That difference is normal, and noticing it is expert thinking.

## Try it in RStudio

Open RStudio, set your working folder to the unzipped practice folder, then run this in the Console, line by line. Say out loud what each line does and why. That is also your Mercor narration practice: what, where, why.

```r
# Read the reference file. readLines gives one text line at a time.
lines <- readLines("input/aire_reference_cds.fasta")

# The first line is the header. It starts with > and names the sequence.
lines[1]

# Keep only the sequence lines, then join them into one long string.
seq_lines <- lines[!grepl("^>", lines)]
seq <- paste(seq_lines, collapse = "")
seq <- toupper(seq)

# Question 1 and 2: length, and does it divide by 3?
nchar(seq)
nchar(seq) %% 3

# Question 3: count each base, then work out GC percent.
counts <- table(strsplit(seq, "")[[1]])
counts
100 * (counts["G"] + counts["C"]) / nchar(seq)

# Question 4: first three bases and last three bases.
substr(seq, 1, 3)
substr(seq, nchar(seq) - 2, nchar(seq))
```

## What you should see for the reference

- Header: AIRE reference CDS, NM_000383.4, human AIRE coding sequence
- Length: **1638** bases
- Length divided by 3 leaves **0**, as a coding sequence should
- GC content: about **67.8 percent**
- Starts with **ATG**, ends with **TGA**, a proper start and stop

If your numbers match, your reading of the file is correct. That small check is what stops big mistakes later.

## Your turn, one small exercise

Run the same code on `input/practice_construct.fasta`. Change only the file name in the first line.

Then send me a screenshot of your Console, or just tell me three numbers:

1. The construct length
2. What the length divided by 3 leaves over
3. The GC percent

One hint before you start: the construct is not a pure coding sequence. It carries extra bases around the AIRE part, so do not panic if the first three bases are not ATG. In Lesson 2 we will use exactly that observation to find where the coding part begins, and then hunt the fault.

## Words to keep

- **FASTA**: a plain text format, a `>` header line plus sequence lines.
- **CDS**: coding sequence, the part that is translated into protein, read in codons.
- **Codon**: three bases that code for one amino acid, or a stop.
- **GC content**: the percentage of bases that are G or C.
- **Flanking sequence**: extra bases before or after the part you care about, common in constructs and primers.

You already know the biology, Md. Bioinformatics is mostly asking your biology questions in a careful order, and letting the computer count. We will build it that way, one lesson at a time, always on real sequences.

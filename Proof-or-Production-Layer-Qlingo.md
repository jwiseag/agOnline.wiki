Use this to tag a design layer that will appear only in proofs, but not in production files:

```

GetEnv("JobType") = "PROOF"

```

Use this to tag a design layer that will appear only in the production file, but not in the proof files:

```

GetEnv("JobType") = "PRINT"

```
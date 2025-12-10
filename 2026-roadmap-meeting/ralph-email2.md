Email note from Ralph...

```
From rhc@pmix.org Mon Dec  8 21:13:23 2025
Date: Mon, 8 Dec 2025 21:09:50
From: Ralph Castain
To: "Happ, Sonja", "Naughton III, Thomas", Tim Wickberg, Aurelien Bouteiller, Jeff Squyres, "Pritchard, Howard Porter", BSC, Norbert Eicker
Subject: [EXTERNAL] Re: PMIx release strategy


To aid in the discussion, I have compiled a spreadsheet of the mapping of
PMIx functions to OMPI versions. You can see that PRRTE (i.e., mpirun for
OMPI) includes support for a considerably broader range of PMIx than OMPI’s
MPI layer actually uses. However, a number of other people use various
combinations of those features, so removing them wouldn’t make a lot of
sense. My approach instead has been to increasingly isolate the backend
support for the various features to avoid conflicts (i.e., where changes to
one impact another), even though it creates some code duplication.

Ralph
```

 - [Attachment: PMIxMatrix.pdf](PMIxMatrix.pdf)
 - [Attachment: PMIxMatrix.xlsx](PMIxMatrix.xlsx)


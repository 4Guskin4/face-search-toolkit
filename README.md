# Face Search Toolkit

Working notes for **reverse face search**. Short, practical, and ordered the way a real lookup runs - photo first, verification second.

The tooling behind this lives at [FaceSeek](https://faceseek.online/?utm_source=github&utm_medium=repo&utm_campaign=4Guskin4).

## Order of operations

1. Confirm the photo is usable (sharp, recent, single face).
2. Run the reverse face search.
3. Take every match as a lead, never as a fact.
4. Cross-check with a contact details search source and a second appearance.
5. Record what confirmed and what did not.

## Checklist

- [ ] photo cropped to one face
- [ ] no watermark or filter
- [ ] match verified with two sources
- [ ] phone / email belongs to the same person

[FaceSeek](https://faceseek.online/?utm_source=github&utm_medium=repo&utm_campaign=4Guskin4) - reverse face search from a single upload.

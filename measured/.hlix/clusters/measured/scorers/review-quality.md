---
description: Did the review agent give a verdict the checklist supports?
agents: [review-agent]
passingScore: 0.5
samplingRate: 100
labels:
  - value: supported
    description: Every comment names a file and a line, and the verdict follows from them.
    score: 1
  - value: partly
    description: The verdict is right, but a comment is vague.
    score: 0.5
  - value: unsupported
    description: The verdict does not follow from the comments, or a comment names nothing.
    score: 0
---
Read the review agent's verdict and its comments. Choose the label that fits.

## Basics
- Classify based on features that intermittently cluster similar items together, eventually driving to final classification
- Select the feature that can quickly Narrow down to decisive results
![decision-tree v1](https://user-images.githubusercontent.com/30515738/217702336-299beebb-bea0-4f9d-bd43-e899cea788fe.png)



### Decision 1 : Explore Features
- A good feature is the one that helps arrive at pure form quicker

### Decision 2: When to stop splitting
- When further splitting does not improve beyond minimum threshold

## Entropy
- Measurement of impurity
- p0 and p1 are the most pure. p0.5 is the most impure
- Equation : `H(p1) = -p1 * log2(p1) - p0 * log2(p0)`

![entropy](https://user-images.githubusercontent.com/30515738/217703854-1fe6b21a-98a2-48a4-b5e3-53a88d2043c0.png)

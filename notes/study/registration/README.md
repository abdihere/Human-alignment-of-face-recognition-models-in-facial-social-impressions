# Registered commit

The registration (https://osf.io/evgjc) cites the tag `prereg-freeze`. At registration, on 26 November 2026, the tag marked commit `e53be1bf9688730f0f369814215dad571e492777`.

Two files with per-face ratings, `results/data/trait_scores_20.csv` and `results/data/cfd_faces.csv`, were later removed from the history of the repository. They derive from the 10k US Adult Faces Database and the Chicago Face Database, which are available from their owners under licence. The removal changed the hash of every commit from 23 November 2026 onwards. All other files are identical at each tag. The repository was recreated at the same address on this occasion, so its creation date on GitHub is later than the registration.

| Tag | Original commit | Present commit |
| --- | --- | --- |
| `prereg-freeze` | `e53be1bf9688730f0f369814215dad571e492777` | `55ef843e89daf7c9ccbd7ae9ba533219882e6f0c` |
| `real-run` | `02c117026581039a86aceb261d5436d7b906728b` | `91bd248902f0e9dc370a931c28a4beec59332842` |
| `added-analyses` | `6353c33d84926c501c0c2641763e9378dec9f3f8` | `f53cd78dd4eb326150542b34e6200abae6bf7785` |

## Verification

`prereg-freeze.commit` is the original commit, and `prereg-freeze.tree` lists its files with their Git hashes. Together they reproduce the registered hash and show which files are absent from the present tag. From the root of the repository:

```bash
cd notes/study/registration
git hash-object -t commit prereg-freeze.commit        # e53be1bf..., the registered commit
export GIT_INDEX_FILE=$(mktemp -u)
git update-index --index-info < prereg-freeze.tree
git write-tree --missing-ok                           # 9580049c..., the tree named in the commit
unset GIT_INDEX_FILE
git ls-tree -r --full-tree prereg-freeze | diff prereg-freeze.tree -    # two lines, the removed files
```

Notebook 01 writes both files from the original databases. `git hash-object FILE` then returns the hash listed in `prereg-freeze.tree`.

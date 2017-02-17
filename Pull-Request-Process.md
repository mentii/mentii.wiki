# Create Pull Request
1. Create a description that includes what changed, how to test the changes, and note anything that may perform differently than expected.
2. Add all other members as reviewers
3. Add your pull request to the current sprint milestone

### Template
```
[Description of PR and what it does]

**Significant Changes**
1. [change 1]
2. [change 2]
3. [...]

**How to Test**
1. [step 1]
2. [...]

**Notes**
[notes]
```

# Review Pull Request
1. Review code changes for any style or syntactic errors
2. Test code locally
3. Test code on staging
4. Ensure that pull request satisfies the acceptance criteria for the related issue
5. Add acceptance notes, rejection reasons or comments

# Merge Pull Request
In order to merge your pull request, one of the following cases needs to occur:

1. Three acceptances have happened and three days (72 hours from creation) have passed with no rejections
2. A rejection has occurred by one or more reviewers, rejection reason has been addressed and all four reviewers have accepted the changes

# After Merge
1. Move related issue to the Done column on the board
2. Mark related issue as closed and merged
3. Delete branch
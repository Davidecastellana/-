# Test Fresh Checkpoint

A fresh workflow to test checkpoint/restore functionality.

## Steps
1. **01-create-files** - Create initial data files
2. **02-transform** - Modify/transform the data
3. **03-review** - Review and create report

## Test Scenario
Run the workflow, then at step 3's HITL:
- Choose "Comment & Retry" with some feedback
- Watch the system restore the checkpoint
- The step should re-run with your feedback

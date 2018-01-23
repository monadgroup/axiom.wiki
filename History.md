History is designed around three components:

 - A `HistoryList`, which contains the master list of actions and an index to the current undo/redo position.
 - `HistoryAction`, named actions added by the UI. These represent the individual units that are undone or redone, and are made up of one or more `HistoryOperation`s.
 - `HistoryOperation`, an action added by the model when something is changed.

The API looks like follows:

```cpp
HistoryList list;

list.startAction("Delete Node"); // in the GUI layer

list.appendOperation(std::make_unique<DeleteNodeOperation>(node.get())); // in the model layer

list.endAction("Delete Node");   // in the GUI layer
```

Operations must be able to go both directions (that is, undo and redo). As soon as an operation is appended, it's `redo` method is called. The `first` parameter allows the operation to do something different in this redo, if required.

Operations can assume that the model state before `redo` is the same as after `undo`, and must ensure the state after `redo` is the same as before `undo`. (although pointers might have changed, don't keep weak references around!)

Currently, `HistoryList` length is uncapped - that is, the undo/redo list lasts forever. In the future it might be limited depending on how memory usage pans out in large projects.
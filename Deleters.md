The following guidelines define how the Getter functions must be coded to be compatible with PyBuses.

## Stop Deleters

- Stop Deleters delete an existing stop saved on a local or controlled storage, usually stored by a getter beforehand.
- Deleters receive as parameter the Stop ID of the Stop to delete, and return True/False.
- If the Stop was deleted, the Deleter must return True.
- If the Stop was not deleted but no errors happened, most probably because it was not registered on the data storage,
  the Deleter must return False.
- If some error happened when deleting the stop using a Deleter, or the resource is not available,
  the deleter must throw the StopDeleterUnavailable() exception.

## Bus Deleters

Not implemented yet.

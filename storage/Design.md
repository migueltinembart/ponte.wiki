# Storage Design

The following considerations have been made for implementing the storage backend of the application. 

## Storage Type

Generally the storage type should not matter. In this case the decision has been made to use a key-value store like Redis, KeyDB or Valkey. As long as the RESP3 protocol is in use, the underlying store does not matter. 

The reasons for using a key-value store are the following:

- Easier High Availability
- leaner footprint
- getting new experience with an otherwise never used database technology

## Implementation

To abstract the use of storage within ponte, the creation of an abstraction layer is needed. The repository pattern can help in this case and provide a simpler api when managing entities on the storage layer.

This is a simple example of a storage abstraction with the repository pattern, which helps to explain the usecase.

```py
from abc import ABC, abstractmethod

class AbstractRepository(ABC):
    
    @abstractmethod
    def get(self):
        pass

    @abstractmethod
    def post(self):
        pass

    @abstractmethod
    def update(self):
        pass

    @abstractmethod
    def delete(self):
        pass
```

Any class which implements this abstract base class will be able to provide an implementation for their own storage layer.

In the case of ponte however, the repository pattern will represent a model of the data to abstract away the retrieval and creation of instances for the model. The model will directly represent a namespace inside the data structure representation inside the storage, and providing a redis specific abstraction.



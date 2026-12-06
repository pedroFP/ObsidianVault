In GO, the [context](https://go.dev/blog/context) package provides a way to manage cancellable contexts that can be used to signal the termination of long-running operations.
# What is Context
A context represents a request or operation that may need to be cancelled due to some external reason, such as a user pressing "Cancel" on their browser. It provides a way to signal the termination of long-running operations, allowing them to cleanup resources and terminate properly.
# Why Use Context?
* **Allow for cancellable requests**: By suing contexts, you can create request-response system that allow clients to cancel pending requests.
* **Improve error handling**: Contexts enable better error handling by providing a way to signal errors and exceptions.
* **Simplify cancellation**: Contexts make it easy to cancel long-running operations, reducing the need for manual cleanup.
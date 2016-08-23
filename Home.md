Welcome to the ASYNC wiki!

# Tuning environment variables
* **ASYNC_BUFFER_ALIGNMENT** Align all buffers to this value or 0 for no alignment. This is useful if the I/O method requires aligned memory. Default: No alignment
* **ASYNC_ASYNC_MPI_COPY** Set this to non-zero to use asynchronous MPI send for buffers and parameters. Only available in asynchronous MPI mode. Default: Use synchronous MPI send.
* **ASYNC_MPI_MAX_SEND** The maximum amount of bytes that can be send in a single MPI send. Default: 1 GiB (should not be changed)
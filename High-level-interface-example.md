For the high level interface, you need to implement three classes:
* The dispatcher, responsible for splitting the communicator into compute and I/O nodes
* An I/O module responsible for one output
* An I/O executor

You have to implement only the last two. The dispatcher is provided by the library.

The I/O module:
```c++
#include "async/Module.h"
#include "MyIOExecutor.h"
    
class MyIOModule : ::Module<MyIOExecutor, InitParam, Param>
{
private:
    MyIOExecutor executor;

    unsigned long numElements;

public:
    // This function will be executed for nodes
    void setUp()
    {
        // Has to be called here
        setExecutor(executor);
    }

    void init(const char* filename, const double* data, unsigned long numElements)
    {
        // Add buffer to transfer the file name
        // The last parameter tells ASYNC that the buffer content will be the same on all nodes
        addSyncBuffer(filename, strlen(filename), false);

        // Add buffer to transfer the data (required later)
        addBuffer(data, numElements*sizeof(double));

        // Send filename
        sendBuffer(0, strlen(filename));

        // Call executor.execInit(param)
        InitParam param;
        callInit(param);

        // Store the number of elements for later
        this->numElements;
    }

    void write(double timestep)
    {
        // Send the data buffer
        sendBuffer(1, numElements * sizeof(double));

        //  Trigger the write, this will call executor.exec(param)
        Param param;
        param.timestep = timestep;
        call(param);
    }

    void close()
    {
        // Wait for the last IO step
        wait();
    
        // Finalize the I/O module
        finalize();
    }
    
    // Is called on compute and I/O nodes
    void tearDown()
    {
        // Has to be called here
        executor.finalize();
    }
};
```

The I/O executor:
```c++
#include "async/ExecInfo.h"

struct InitParam {
    // List all parameters required for initialization
};

struct Param {
    // List all parameters required for writing one time step:
    double timestep;
};

class MyIOExecutor
{
private:
    // file handle, etc.

public:
    void execInit(const async::ExecInfo &info, const InitParam &param)
    {
        // Get the file name
        const char* filename = static_cast<const char*>(info.buffer(0));

        // Get the size of the data
        unsigned long size = info.bufferSize(1) / sizeof(double);

        // Open the file ...
    }

    void exec(const async::ExecInfo &info, const Param &param)
    {
        const double* data = static_cast<const double*>(info.buffer(1));
        unsigned long size = info.bufferSize(1) / sizeof(double);

        // Write the data
     }

     void finalize()
     {
         // Close the file
     }
};
```
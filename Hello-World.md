Write your first hello world server:

```cpp
#include "WFWebServer.h"
#include "WFHttpMsg.h"
#include "workflow/WFFacilities.h"
#include "workflow/HttpUtil.h"
#include <csignal>
#include "json.hpp"

using namespace wfrest;

using json = nlohmann::json;

static WFFacilities::WaitGroup wait_group(1);

void sig_handler(int signo)
{
	wait_group.done();
}

int main()
{
    signal(SIGINT, sig_handler);

    WFWebServer svr;

    // curl -v http://ip:port/hello
    svr.Get("/hello", [](const HttpReq* req, HttpResp* resp) {
        resp->String("world\n");
    });
    
    // curl -v http://ip:port/data
    svr.Get("/data", [](const HttpReq* req, HttpResp* resp) {
        resp->Data("Hello world\n", 12 /* true */);
    });

    if (svr.start(9001) == 0)
    {
        wait_group.wait();
	svr.stop(); 
    }
    else
    {
        fprintf(stderr, "Cannot start server");
	exit(1);
    }

}

```
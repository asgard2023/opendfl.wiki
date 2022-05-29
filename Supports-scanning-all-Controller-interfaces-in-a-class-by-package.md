### Supports scanning all Controller interfaces in a class by package

 **Scan all Controller interfaces in a class by package name**   
Support to find classes in jar package from springboot war  
Supports scanning annotations and attribute values of annotations in classes
```
    /**
     * Load interface information for all Controller from classes or class in jar 
     * and related to current run count or maxRunTime
     *
     * @param request   HttpServletRequest
     * @param requestVo RequestVo
     * @return ResultData
     */
    @RequestMapping(value = "/requestScans", method = {RequestMethod.POST, RequestMethod.GET})
    @CheckLogin
    public ResultData requestScans(HttpServletRequest request, RequestVo requestVo
            , @RequestParam(value = "type", required = false, defaultValue = "current") String type
            , @RequestParam(value = "day", required = false, defaultValue = "-1") Integer day) {
        String token = RequestUtils.getToken(request);
        UserVo userVo = dflUserLoginBiz.getUserByToken(token);
        checkUserPermission(userVo, UserOperType.VIEW);
        String pkg = request.getParameter("pkg");
        pkg = (String) CommUtils.nvl(pkg, "org.ccs.opendfl");
        AuditLogUtils.addAuditLog(request, userVo, "list", "ok", TIME_NULL);
        //Find all annotations under Controller, as well as frequency limit, distributed lock configuration parameters
        List<RequestVo> list = AnnotationControllerUtils.getControllerRequests(pkg);
        List<RequestShowVo> showList = list.stream().map(RequestShowVo.class::cast).collect(Collectors.toList());

        //Support query interface by requestUri
        if (StringUtils.isNotBlank(requestVo.getRequestUri())) {
            showList = showList.stream().filter(t -> t.getRequestUri().contains(requestVo.getRequestUri())).collect(Collectors.toList());
        }

        //Display the invocation status of each interface from startup to the present (the number of invocations, the maximum duration of the invocation time exceeding 1 second, the number of overruns)
        requestRunCount(type, day, showList);
        return ResultData.success(showList);
    }
```

 **The function query effect is as follows**  
![Controller interfaces](https://opendfl-1259373829.cos.ap-guangzhou.myqcloud.com/doc/imgs/controller_scan.png)

 **Support for checking recent data**   
The system uses the zset of redis to store a record of the number of calls to each interface that has calls and the maximum execution time.  
The system uses the local cache to record the number of calls, and synchronizes it to the zset of redis every 10 seconds through an asynchronous single thread
![Support query recent data](https://opendfl-1259373829.cos.ap-guangzhou.myqcloud.com/doc/imgs/controller_scan_timeType.png)

 **Core code**   
See: the following code in the opendfl project:    
[org.ccs.opendfl.core.utils.AnnotationControllerUtils.java](https://github.com/asgard2023/opendfl/blob/master/opendfl-core/src/main/java/org/ccs/opendfl/core/utils/AnnotationControllerUtils.java)   
[org.ccs.opendfl.core.utils.AnnotationClassUtils.java](https://github.com/asgard2023/opendfl/blob/master/opendfl-core/src/main/java/org/ccs/opendfl/core/utils/AnnotationClassUtils.java)

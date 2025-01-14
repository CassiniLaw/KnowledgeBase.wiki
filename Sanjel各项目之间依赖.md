目前Sanjel运行的项目中
大多数项目正常运行需要依赖其他项目
需要在配置文件中进行配置
使其能够在运行时候正确地访问到依赖项目

依赖项目的地址需要根据实际情况进行配置
但是每个项目的依赖项目是一定的

具体列表如下：
| No.（序号） | Name（项目名称） | Url（项目地址） |
| ----------- | ----------------------- | ------------------------------------------ |
| 1.          | EServiceR6WCFServices | http://[服务器地址]/EServiceR6WCFServices/ |
| 2.          | eServiceMDM.WebApi    | http:// [服务器地址]/eServiceMDM.WebApi |
| 3.          | eServiceExpress       | http://[本机IP]:20815 |
| 4.          | eServiceOnline.WCFServices | http://[服务器地址]/EServiceR6WCFServices/ |
| 5.          | eProgram | |
| 6.          | SanjeleService | |
| 7.          | eServiceOnline | |
| 8.          | eServiceLocalDataManager | |


```mermaid
classDiagram
    class `eServiceMDM.WebApi`{
        <<WebApi>>
        +String 项目地址 = "http:// [服务器地址]/eServiceMDM.WebApi"
    }

    class EServiceR6WCFServices {
        <<WcfService>>
        +String 项目地址 = "http://[服务器地址]/EServiceR6WCFServices/"
    }
    EServiceR6WCFServices ..>`eServiceMDM.WebApi`

    class eServiceExpress{
        +String 项目地址 = "http://[本机IP]:20815"
    }

    class `eServiceOnline.WCFServices`{
        <<WcfService>>
        +String 项目地址 = "http://[服务器地址]/EServiceR6WCFServices/"
    }
    `eServiceOnline.WCFServices` ..>`eServiceMDM.WebApi`

    class eProgram{
    }
    eProgram ..>EServiceR6WCFServices
    eProgram ..>`eServiceMDM.WebApi`

    class SanjeleService{
    }
    SanjeleService ..>eServiceExpress
    SanjeleService ..>EServiceR6WCFServices

    class eServiceOnline{
    }
    eServiceOnline ..>`eServiceMDM.WebApi`

    class `eServiceOnline.WebAPI`{
        <<WebApi>>
    }
    `eServiceOnline.WebAPI` ..>`eServiceMDM.WebApi`
    `eServiceOnline.WebAPI` ..>`eServiceOnline.WCFServices`

    class eServiceExpress{
    }
    eServiceExpress ..>EServiceR6WCFServices
 
    class eServiceLocalDataManager{
    }
    eServiceLocalDataManager ..>`eServiceMDM.WebApi`
 
```
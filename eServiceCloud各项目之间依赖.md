
依赖项目的地址需要根据实际情况进行配置
但是每个项目的依赖项目是一定的

具体列表如下：
| No.（序号） | Name（项目名称） | Url（项目地址） |
| ----------- | ----------------------- | ------------------------------------------ |
| 1.          | Sanjel.eServiceCloud.Blazor    | |
| 2.          | Sanjel.eServiceCloud.Code| |
| 3.          | SanjelLibrary| |
| 4.          | SanjelData| |
| 5.          | Azure AD/Storage| |


```mermaid
classDiagram
    
class `Sanjel.eServiceCloud.Blazor`{
        <<Web App>>
    }
   class `Sanjel.eServiceCloud.Code`{
      
    }
   `Sanjel.eServiceCloud.Code`..> `Sanjel.eServiceCloud.Blazor`
 
    class `SanjelLibrary`{
    }
   `Sanjel.eServiceCloud.Code`..>`SanjelLibrary`
class `SanjelData`{
    }
   `Sanjel.eServiceCloud.Code`..>`SanjelData`

class `Azure AD/Storage`{
    }
   `Sanjel.eServiceCloud.Code`..>`Azure AD/Storage`
 
```
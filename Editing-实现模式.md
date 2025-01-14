## 架构模式
* 权限验证实现模式
   [权限验证实现模式](https://github.com/Sanjel-Energy-Services/eServiceCloud/wiki/%E6%9D%83%E9%99%90%E9%AA%8C%E8%AF%81%E5%AE%9E%E7%8E%B0%E6%A8%A1%E5%BC%8F)
* Validation实现模式
  [Validation实现模式](https://github.com/Sanjel-Energy-Services/eServiceCloud/wiki/Validation%E5%AE%9E%E7%8E%B0%E6%A8%A1%E5%BC%8F)
* Service实现模式
```mermaid
classDiagram
 
    namespace Microsoft.Extensions.DependencyInjection {
        class ServiceCollectionServiceExtensions {
            <<static>>
            + AddScoped(...)$
        }
    }



    namespace Sanjel.DigitalResourceBoard.Core {
        class Services.IDependentDataService {
            <<interface>>
        }
        class Services.DependentDataService {
        }
        class Common.DependencyInjectionExtensions {
            <<static>>
            IServiceCollection AddSanjelMdm(this IServiceCollection services, SanjelMdmOptions options)$
        }
    }
    Services.DependentDataService ..|> Services.IDependentDataService
    Common.DependencyInjectionExtensions ..> Services.DependentDataService
    Common.DependencyInjectionExtensions ..> ServiceCollectionServiceExtensions
  


        namespace System{
            class IObservable{
                <<interface>>
            }
        }

        namespace Sanjel.DigitalResourceBoard.Core.Services{
            class ActivePageViewService {  
            }
            class IActivePageViewService {
                    <<interface>>    
            }
            class AuthService {  
            }
            class IAuthService {  
                <<interface>> 
            }
           
            class MappingService {  
                IDependentDataService _dependentDataService;
            }
            class IMappingService {  
                <<interface>> 
            }

            class DomainEntityDataService {  
            }
             class IDomainEntityDataService {  
                <<interface>> 
            }

        }
        MappingService --|> Services.DependentDataService
    AuthService ..|> IAuthService
    MappingService ..|> IMappingService
    ActivePageViewService ..|> IActivePageViewService
    IActivePageViewService ..|> IObservable
    DomainEntityDataService ..|> IDomainEntityDataService


    namespace Sanjel.DigitalResourceBoard.Blazor {
        class Program {
            <<static>>
            + main()
        }
    }

    Program ..> Common.DependencyInjectionExtensions

```
## 领域类实现模式
* [无聚合成员的单个实体类映射为单表单个Web页面](https://github.com/Sanjel-Energy-Services/eServiceCloud/wiki/%E6%97%A0%E8%81%9A%E5%90%88%E6%88%90%E5%91%98%E7%9A%84%E5%8D%95%E4%B8%AA%E5%AE%9E%E4%BD%93%E7%B1%BB%E6%98%A0%E5%B0%84%E4%B8%BA%E5%8D%95%E8%A1%A8%E5%8D%95%E4%B8%AAWeb%E9%A1%B5%E9%9D%A2)


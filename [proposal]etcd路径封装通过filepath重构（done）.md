done

https://github.com/entertainment-venue/sm/commit/e0b9fed4bddfc2b302ad78dafeb94c573c06f24e

https://github.com/entertainment-venue/sm/commit/0761e21517bdb01cfaea282af13492d5f22540c6

https://github.com/entertainment-venue/sm/commit/ed22cf9bba993db04f7c872141e5406b93299ade

其实不去做改造也可，但这类路径的封装方法一般比较简单，但随着系统逻辑增加，这块的被依赖程度会越来越高，所以改动风险就比较大，越是基础层的逻辑，越早做好单测，否则很容易对系统的稳定程度造成打击，开发过程中就发现，一些方法的边界case在逻辑中用到了，但是重构没有照顾到，review代码的时候才发现，虚惊一场。
要弄清楚这个问题首先得明白@Controller和@RestController这2个注解的区别，@Controller配合@ResponseBody注解才表示返回json格式的数据，而@RestController注解则相当于@Controller加上@ResponseBody注解的效果，默认返回json格式数据，因此要想返回页面，需要把@RestController注解改为@Controller注解，如果某个特定方法确实需要返回json格式而不是某个页面，则在@RequestMapping注解上加上@ResponseBody注解即可。

![](https://raw.githubusercontent.com/wiki/chengwengao/SpringBoot-Learning/images/velocity页面配置说明.png)
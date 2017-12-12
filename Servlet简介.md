# 一、Servlet简介

## 1.1 Servlet是什么

   Java Servlet 是运行在 Web 服务器或应用服务器上的程序，它是作为来自 Web 浏览器或其他 HTTP 客户端的请求和 HTTP 服务器上的数据库或应用程序之间的中间层。

   使用 Servlet，您可以收集来自网页表单的用户输入，呈现来自数据库或者其他源的记录，还可以动态创建网页。

   Java Servlet 通常情况下与使用 CGI（Common Gateway Interface，公共网关接口）实现的程序可以达到异曲同工的效果。但是相比于 CGI，Servlet 有以下几点优势：

* 性能明显更好。

* Servlet 在 Web 服务器的地址空间内执行。这样它就没有必要再创建一个单独的进程来处理每个客户端请求。

* Servlet 是独立于平台的，因为它们是用 Java 编写的。

* 服务器上的 Java 安全管理器执行了一系列限制，以保护服务器计算机上的资源。因此，Servlet 是可信的。

* Java 类库的全部功能对 Servlet 来说都是可用的。它可以通过 sockets 和 RMI 机制与 
* applets、数据库或其他软件进行交互。

# 二、.Servlet包

 ## 2.1 javax.servlet

    interface RequestDispatcher  //定义一种对象，用于从客户接受请求，并将请求发送到服务器上任何指定的资源，如一个Servlet 、JSP 或 HTML 文件。
    interface Servlet            //定义了所有 Servlet 必须实现的方法。
    interface ServletConfig      //定义Servlet config 对象，由Servlet 引擎用在 Servlet 初始化时，向 Servlet 传递信息。
    interface ServletContext     //定义了一系列方法，以便Servlet与其运行的环境通信。
    interface ServletRequest     //定义了用于向Servlet传递客户请求信息的对象。
    interface ServletResponse    //定义了一个对象，由Servlet用于向客户发送响应。
    interface SingleThreadModel  //用于保证Servlet在任一时刻，只处理一个请求。
    class GenericServlet         //继承Servlet接口，定义了一个通用的，与协议无关的Servlet。
    class ServletInputStream     //定义了一个输入流，用于由Servlet从中读取客户请求的二进制数据。
    class ServletOutputStream    //定义了一个输出流，用于由Servlet向客户发送二进制数据。
    class ServletException       //定义了一个当Servlet遇到问题时可以抛出的异常。
    class UnavailableException   //定义了一种异常，用于由Servlet指明它永远或暂时不可用。

 ## 2.2 javax.servlet.http
    
    interface HttpServletRequest         //继承了ServletRequest 接口，为HTTPServlet 提供请求信息。
    interface HttpServletResponse        //继承了ServletResponse 接口，为HTTPServlet 输出响应信息提供支持。
    interface HttpSession                //为维护 HTTP 用户的会话状态提供支持。
    interface HttpSessionBindingListener //使得某对象在加入一个会话或从会话中删除时能够得到通知。
    interface HttpSessionContext         //由Servlet 2.1 定义，该对象在新版本已不被支持。
    class Cookie                         //用在Servlet 中使用Cookie 技术
    class HttpServlet                    //定义了一个抽象类，继承 GenericServlet 抽象类，应被 HTTPServlet 继承。
    class HttpSessionBindingEvent        //定义了一种对象，当某一个实现了HttpSessionBindingListener接口的对象被加入会话或从会话中删除时，会收到该类对象的一个句柄
    class HttpUtils                      //提供了一系列便于编写HTTPServlet 的方法。

# 三、servlet生命周期

    实例化阶段：服务器对Servlet进行实例化，调用Servlet的构造方法

    初始化阶段：服务器调用Servlet的init方法进行初始化（只在第一次请求时调用）。

    请求处理阶段：服务器调用Servlet的service方法，然后根据请求方式调用相应的doXXX方法。

    服务终止阶段：服务器调用Servlet的destroy方法销毁Servlet实例。
    
   ### init() 方法
        init 方法被设计成只调用一次。它在第一次创建 Servlet 时被调用，在后续每次用户请求时不再调用。
        当用户调用一个 Servlet 时，就会创建一个 Servlet 实例，每一个用户请求都会产生一个新的线程，适当的时候移交给 doGet 或 doPost 方法。init() 方法简单地创建或加载一些数据，这些数据将被用于 Servlet 的整个生命周期。
        init 方法的定义如下：

         public void init() throws ServletException {
            // 初始化代码...
         }
  ### service() 方法
       service() 方法是执行实际任务的主要方法。Servlet 容器（即 Web 服务器）调用 service() 方法来处理来自客户端（浏览器）的请求，并把格式化的响应写回给客户端。
       每次服务器接收到一个 Servlet 请求时，服务器会产生一个新的线程并调用服务。service() 方法检查 HTTP 请求类型（GET、POST、PUT、DELETE 等），并在适当的时候调用 doGet、doPost、doPut，doDelete 等方法。
       下面是该方法的特征：

         public void service(ServletRequest request,ServletResponse response) throws ServletException, IOException{
            
         }

### doGet() 方法
     GET 请求来自于一个 URL 的正常请求，或者来自于一个未指定 METHOD 的 HTML 表单，它由 doGet() 方法处理。

         public void doGet(HttpServletRequest request, HttpServletResponse response) 
             throws ServletException, IOException {
             // Servlet 代码
          }

### doPost() 方法
      POST 请求来自于一个特别指定了 METHOD 为 POST 的 HTML 表单，它由 doPost() 方法处理。

         public void doPost(HttpServletRequest request,HttpServletResponse response)
              throws ServletException, IOException {
              // Servlet 代码
         }

### destroy() 方法
      destroy() 方法只会被调用一次，在 Servlet 生命周期结束时被调用。destroy() 方法可以让您的 Servlet 关闭数据库连接、停止后台线程、把 Cookie 列表或点击计数器写入到磁盘，并执行其他类似的清理活动。
      在调用 destroy() 方法之后，servlet 对象被标记为垃圾回收。destroy 方法定义如下所示：
  
          public void destroy() {
            // 终止化代码...
          }
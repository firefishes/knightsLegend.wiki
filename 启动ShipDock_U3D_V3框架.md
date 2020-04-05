
1、新建一个继承自 MonoBehaviour 的脚本

2、在新建的脚本增加内置函数 Start()，在 Start() 方法添加启动框架的代码：

`    private void Start()
    {
        ShipDockApp.StartUp(m_FrameRate, OnShipDockStart);
    }

    private void OnShipDockStart()
    {
        ShipDockApp app = ShipDockApp.Instance;
        app.AddStart(OnAppStarted);
    }
    
    private void OnAppStarted
    {
        Debug.Log("Hellow ShipDock world! ");
    }
`

    使用 ShipDockApp.Instance 访问框架应用的单例。OnShipDockStart 方法为框架启动完毕的回调函数，ShipDockApp.StartUp 的第二个参数在单例内部同样是使用 AddStart 方法增加框架启动的回调。
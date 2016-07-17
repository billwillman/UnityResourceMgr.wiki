## LoadConfigs
说明：加载AssetBundles.xml的AB信息描述文件
### 参数：
        OnFinish：加载配置完毕回调函数

## LoadScene
说明：同步加载场景
### 参数：
        sceneName：场景名
        isAdd：是否是添加方式（即 Application.LoadLevelAdditive）
**返回值：类型bool, 表明加载成功还是失败。**
### 示例：非添加方式同步加载一个1.unity的场景
    ResourceMgr.Instance.LoadScene("1", false);

## LoadSceneAsync
说明：异步加载场景
### 参数：
        sceneName：场景名
        isAdd：是否是添加方式（即 Application.LoadLevelAdditive）
        onProcess: 场景加载的进度回调事件
**返回值：类型bool, 表明加载成功还是失败。**

## CloseScene
说明：场景关闭退出。在Load一个新场景时，需要先关闭当前场景（会将此场景的AB进行引用计数-1）
### 参数：
         sceneName：场景名
### 示例：关闭当前为1.unity的场景
    ResourceMgr.Instance.CloseScene("1");

## CreateGameObject
说明：创建实例化一个GameObject
### 参数：
        fileName：需要被实例化的资源文件路径名
**返回值：类型GameObject, 返回实例化后的GameObject。**
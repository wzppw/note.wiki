# ### Welcome to the note wiki!
## 10.24
今天写程序时忘记了非常重要的几点，
 1. 数据中心忘记吧entity.dll复制到E:\WorkSpace\Service\DataCenters\DataCenters\DLL\include_dll中了
 2. 在IBApi中忘记添加appsetting的配置信息，导致无法连接数据中心报错。
 3. [MonitorActionFilter]特性使用时，直接运行打日志方法。
 4.Newtonsoft.Json.JsonConvert.DeserializeObject<List<Entity.tbl_ibyahoomapping>>(obj);  list转string
 5.模糊查询方法x.IBCode.Contains(IBCode)
 6.[Route("api/IbYahoo/query")]    [HttpGet]  grt请求，route中不写传值，方法中带着就行IBCode，Currency
    [MonitorActionFilter]
    public class IbYahooController : ApiController
    {
        [Route("api/IbYahoo/query")]
        [HttpGet]
        public IHttpActionResult GetSymbol(string IBCode,string Currency)
        {

            try
            {

                var tbl_ibyahoomappingStr = service.DataCenters.DataCentersManage.DoWork("DataCenters.tbl_ibyahoomapping", "Query", new Dictionary<string, string>() { });

                var tbl_ibyahoomapping = Newtonsoft.Json.JsonConvert.DeserializeObject<List<Entity.tbl_ibyahoomapping>>(tbl_ibyahoomappingStr);

                var xx = tbl_ibyahoomapping.Where(x => x.Currency == Currency && (x.IBCode.Contains(IBCode))).OrderBy(x => x.IBCode).Take(5);

                return Json(xx);
            }
            catch (Exception ex)
            {
                locallog.Error("500", "GetSymbol Failed", ex.Message);
                return InternalServerError(new Exception("系统错误"));
            }
        }
    }

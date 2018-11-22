Welcome to the C# wiki
Consume an API with Fetching x-csrf-token and sent the token in POST method

```C#
public class LngTriggers
    {

        class CoreDataUtil
        {
            public static String API = "https:YourAPIUrl";
            public static string EApi = "https:Anotherapi";
            public static String USER = "user";
            public static String PASS = "pass";

        }

        public String setPayload(string Title, string Description, string Location)
        {
            return "{ \"Title\": \"" + Title + "\", \"DescText\":\"" + Description
                + "\", \"StartDate\":\"" + DateTime.Now.ToString("yyyy-MM-ddThh:mm:00") + "\", \"StartTime\":\"" + "PT11H00M00S"
                + "\", \"InvLeadId\":\"" + "A000000000189" + "\", \"Location\":\"" + Location
                + "\", \"IncId\":\"" + "" + "\"}";

        }

        public string setEMPayload(string value)
        {
            return "{ \"IndNo\": \"" + "1" + "\", \"to_item\":\"" + value + "\"}";
        }



        public void SendLeak()
        {
            LngTriggers handler = new LngTriggers();
            string payload = handler.setPayload("First Incident test", " PPM", "LNG 2.0");       
            handler.sendToService(payload);
        }

        public void SendEMLeadk()
        {
            string AmountValue = "10500";

            string value = "{" +
                            "\"IndNo\" : \"1\"," +
                            "\"to_item\" : [" +
                            "    {" +
                            "      \"IndNo\" : \"1\"," +
                            "      \"TagId\" : \"S21\"," +
                            "      \"AmountTimestamp\" : \"2018-11-13T01:00:00\"," +
                            "      \"AmountValue\" : \" " + AmountValue + "\"," +
                            "      \"AmountUnit\" : \"PPM\"," +
                            "      \"FaultInd\" : \" \"," +
                            "      \"CalibrationInd\" : \" \"," +
                            "      \"OutofprecisenessOperator\" : \" \"," +
                            "      \"NotavailableInd\" : \" \"," +
                            "      \"Remark\" : \" \"," +
                            "      \"MdefId\" : \"21\"" +
                            "    }" +
                            "  ]" +
                            "} ";
        }


        public void sendToService(string payload)
        {

            string encoded = System.Convert.ToBase64String(System.Text.Encoding.GetEncoding("ISO-8859-1").GetBytes("user:pass"));
            CookieContainer cookies = new CookieContainer();
            HttpWebRequest getCrsrfToken = (HttpWebRequest)WebRequest.Create(CoreDataUtil.API);
            getCrsrfToken.CookieContainer = cookies;


            getCrsrfToken.Method = "GET";

            getCrsrfToken.Headers.Add("X-CSRF-Token", "Fetch");

            getCrsrfToken.Headers.Add("Authorization", "Basic " + encoded);
            HttpWebResponse response = (HttpWebResponse)getCrsrfToken.GetResponse();

            string token = response.Headers.Get("X-CSRF-Token");


            HttpWebRequest SendTrigger = (HttpWebRequest)WebRequest.Create(CoreDataUtil.API);
            SendTrigger.CookieContainer = cookies;
            SendTrigger.Headers.Add("X-CSRF-Token", token);

            SendTrigger.Headers.Add("Authorization", "Basic " + encoded);
            SendTrigger.ContentType = "application/json";
            SendTrigger.Accept = "application/json";
            SendTrigger.Method = "POST";


            using (var streamWriter = new StreamWriter(SendTrigger.GetRequestStream()))
            {
                streamWriter.Write(payload);
            }

            try
            {
                HttpWebResponse imgresponse = (HttpWebResponse)SendTrigger.GetResponse();
                Console.Write(imgresponse.Headers);
                Console.ReadKey();
            }
            catch (Exception ex)
            {
                throw new Exception(ex.Message);
            }
        }

    }
}

```
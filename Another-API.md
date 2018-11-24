Another important code

```C#
class warehouseConfirmCall
    {

      public  void ConfirmDelivery()
        {
            string url = "https:YourUrl";
            X509Certificate2 certificate = new X509Certificate2("C:\\Unity Project\\BlinkStick\\BlinkStick\\Assets\\Resources\\FIORI_ACCESS.p12", "sap123", X509KeyStorageFlags.MachineKeySet);
            string encoded = System.Convert.ToBase64String(System.Text.Encoding.GetEncoding("ISO-8859-1").GetBytes("Purchaser:Welcome1"));
            CookieContainer cookies = new CookieContainer();
            HttpWebRequest getCrsrfToken = (HttpWebRequest)WebRequest.Create(url);
            getCrsrfToken.CookieContainer = cookies;

            getCrsrfToken.ClientCertificates.Add(certificate);
            getCrsrfToken.Method = "GET";

            getCrsrfToken.Headers.Add("X-CSRF-Token", "Fetch");

            getCrsrfToken.Headers.Add("Authorization", "Basic " + encoded);
            HttpWebResponse response = (HttpWebResponse)getCrsrfToken.GetResponse();

            string token = response.Headers.Get("X-CSRF-Token");          

            url = "Yoururl";
            
            HttpWebRequest ConfirmCall = (HttpWebRequest)WebRequest.Create(url);
            ConfirmCall.CookieContainer = cookies;
            ConfirmCall.Headers.Add("X-CSRF-Token", token);
            ConfirmCall.ClientCertificates.Add(certificate);
            ConfirmCall.Headers.Add("Authorization", "Basic " + encoded);
            ConfirmCall.ContentType = "application/json";
            ConfirmCall.Accept = "application/json";
            ConfirmCall.Method = "PUT";
            string body = "{ \"Who\":\"0002000601\",\"Lgnum\":\"VWM1\",\"Vlpla\":\"AR-01-01\",\"Status\":\"C\"}";

            using (var streamWriter = new StreamWriter(ConfirmCall.GetRequestStream()))
            {
                streamWriter.Write(body);
            }

            try
            {
                HttpWebResponse imgresponse = (HttpWebResponse)ConfirmCall.GetResponse();
                Console.Write(imgresponse.Headers);
                Console.ReadKey();
            }
            catch (Exception ex)
            {
                throw new Exception(ex.Message);
            }       
        }
    }
```
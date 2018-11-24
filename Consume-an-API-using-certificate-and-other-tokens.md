This code was created to update Connected Worker safety solution, its an IOT based project. It requires Devices/Worker/Certificate and keys.

```c#

using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Threading;

 public class HitoeCCDemo
    {


        public HitoeCCDemo()
        {

            System.Globalization.CultureInfo oldCi = Thread.CurrentThread.CurrentCulture;
            Thread.CurrentThread.CurrentCulture = new System.Globalization.CultureInfo("en-US");

        }

        public String IOT_SERVICE_DEVICE_P12_FILE_PATH = "C:\\Users\\C5195092\\Source\\Repos\\WarehouseEmulations\\WarehouseEmulations\\";

        class CoreDataUtil
        {

            public static String IOT_SERVICE_DEVICE_P12_FILE_NAME = "hitoe_pos_001-device_certificate.p12";

            public static String IOT_SERVICE_DEVICE_SECRET = "xxx";

  
            //hostname + deviceid  
            public static String IOT_SERVICE_DEVICE_API = "https:hostname+devid";

            public static String SENSOR__ALTERNATE_ID = "xxx";

            public static String CAPABILITY__ALTERNATE_ID = "xxx";
        }

        public String setPayLoad(String capabilityId, String sensorId, String timestamp, String value)
        {
            return "{ \"capabilityAlternateId\": \"" + capabilityId + "\", \"timestamp\": \"" + timestamp + "\", \"sensorAlternateId\": \"" + sensorId + "\", \"measures\": [ " + value + " ] }";
        }


        double getRandomValue(double max, double min)
        {
            Random random = new Random();
            return random.NextDouble() * (max - min) + min;
        }

        void sendToIoTService(String payLoad)
        {
            IOT_SERVICE_DEVICE_P12_FILE_PATH = AppDomain.CurrentDomain.BaseDirectory;

            System.Net.ServicePointManager.ServerCertificateValidationCallback = (a, b, c, d) => { return true; };

            //String encoded = System.Convert.ToBase64String(System.Text.Encoding.GetEncoding("ISO-8859-1").GetBytes("xxx:xxx"));

            X509Certificate2 certificate = new X509Certificate2(System.IO.Path.Combine(IOT_SERVICE_DEVICE_P12_FILE_PATH, CoreDataUtil.IOT_SERVICE_DEVICE_P12_FILE_NAME), CoreDataUtil.IOT_SERVICE_DEVICE_SECRET);

            HttpWebRequest req = (HttpWebRequest)WebRequest.Create(CoreDataUtil.IOT_SERVICE_DEVICE_API);
            //req.Headers.Add("Authorization", "Basic " + encoded);
            if (certificate != null)
                req.ClientCertificates.Add(certificate);

            req.PreAuthenticate = true;
            req.Method = "POST";
            req.ContentType = "application/json;charset=utf-8";
            req.Accept = "application/json";
            req.Timeout = 10000;

            using (var streamWriter = new StreamWriter(req.GetRequestStream()))
            {
                streamWriter.Write(payLoad);
                streamWriter.Flush();

                try
                {
                    HttpWebResponse cwsResponse = (HttpWebResponse)req.GetResponse();
                    using (var streamReader = new StreamReader(cwsResponse.GetResponseStream()))
                    {
                        Console.WriteLine(streamReader.ReadToEnd().ToString());
                    }
                    //Console.WriteLine(cwsResponse.StatusCode);
                }
                catch (WebException ex)
                {
                    throw new Exception(ex.Message);
                }
                catch (Exception ex)
                {
                    throw new Exception(ex.Message);
                }

            }



        }

        public void ContactCWS()
        {



            while (true)
            {
                HitoeCCDemo handler = new HitoeCCDemo();
                long millis = (Int64)(DateTime.UtcNow.Subtract(new DateTime(1970, 1, 1))).TotalMilliseconds;
                double ACC_X = -0.03;
                double ACC_Y = -1.01;
                double ACC_Z = 0.03;
                double fatigue = 0.0;
                double nervousness = 0.0;
                int heart_rate = 90;
                int posture = 50;
                string values = "\"" + fatigue + "\",\"" + nervousness + "\",\"" + heart_rate + "\",\"" + posture + "\",\"" + ACC_X + "\",\"" + ACC_Y + "\",\"" + ACC_Z + "\"";
                string heatPayload = handler.setPayLoad(CoreDataUtil.CAPABILITY__ALTERNATE_ID, CoreDataUtil.SENSOR__ALTERNATE_ID, millis.ToString(), values);

                handler.sendToIoTService(heatPayload);
                System.Threading.Thread.Sleep(2000);
            }

        }



    }
```
# Week 6 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `ServiceCalc` to **AWS Elastic Beanstalk (.NET 8 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Riwaz Bajracharya
- **Student ID:** Riobazz (AWS Academy user5667510)
- **AWS Region:** `us-east-1`
- **Elastic Beanstalk URL:** http://ccd-week6-calc-1797701486.eba-hfccpcbc.us-east-1.elasticbeanstalk.com
- **WSDL Endpoint Tested:** http://ccd-week6-calc-1797701486.eba-hfccpcbc.us-east-1.elasticbeanstalk.com/Service1.svc?wsdl
- **Cleanup Confirmed (EB Environment Terminated):** Yes. Environment `ccd-week6-calc-1797701486` was terminated and application `ccd-week6-servicecalc` was deleted via Elastic Beanstalk.

## Reflection & Observations
1. `wwwroot/default.html` is served at `/` and returned HTTP 200. When an Elastic Beanstalk environment uses a load balancer with `/` as its health-check path, serving `default.html` ensures the load balancer receives a 200 OK response instead of a 404 (since the SOAP endpoint is at `/Service1.svc`), confirming the application is healthy.
2. Both `http://ccd-week6-calc-1797701486.eba-hfccpcbc.us-east-1.elasticbeanstalk.com/` and `/Service1.svc?wsdl` returned HTTP 200. Running `ClientCalc` against `http://ccd-week6-calc-1797701486.eba-hfccpcbc.us-east-1.elasticbeanstalk.com/Service1.svc` with inputs `9` and `2` produced:

   ```text
   Calling http://ccd-week6-calc-1797701486.eba-hfccpcbc.us-east-1.elasticbeanstalk.com/Service1.svc ...
   Add(9, 2)      = 11
   Subtract(9, 2) = 7
   Multiply(9, 2) = 18
   Divide(9, 2)   = 4.5
   Power(9, 2)     = 81
   SquareRoot(9)     = 3
   ```
3. Developing with `.NET 8 + CoreWCF` runs cross-platform on ASP.NET Core (Windows, macOS, and Linux) using the `dotnet` CLI and deploys cleanly to Amazon Linux 2023 PaaS, whereas legacy `.NET Framework 4.8` WCF is tied to Windows and IIS.
4. During initial deployment, `eb-engine.log` reported `StageApplication` failure because PowerShell's `Compress-Archive` on Windows wrote backslashes (`\`) as zip path separators, which Linux `/usr/bin/unzip` rejected. Repackaging `servicecalc-eb.zip` with POSIX forward slashes (`/`) and LF line endings in `Procfile` resolved the issue and deployed cleanly.
5. Terminating Elastic Beanstalk environments after testing shuts down the underlying EC2 instance and associated resources so they do not continue consuming AWS Academy Learner Lab credits or Free Tier hours.

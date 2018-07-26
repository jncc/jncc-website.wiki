Plan agreed with C6 Digital
---------------------------

- The JNCC website ("the Website") is an Umbraco ASP.NET web application which will 'host' the microsites.
- The website will be checked into this here repo. 
- C6D will not have access to the build / deployment servers because they're internal to JNCC. Therefore we will need to enable fully automated deployment of the Website via a `git push`.
- We will do that using Jenkins and Octopus Deploy.
- This is analogous to C6D's usual deployment method, which is to use MS WebDeploy.
- Once the website is live, deployments should be fairly infrequent.
- We will need a pre-prod web environment. I suggest in this case we should have two dedicated release branches, `live` and `beta` that deploy to those respective environments. Both would use the live database.

When updating a microsite:
- We push a new **version** into Nuget.org (package repo needs to be public so that C6D can also dev locally)
- SOMEONE updates the **referenced version** in the Website's `packages.config` and does a `git push`.
- The build can be tested locally first, and on the Beta environement.
- The Website builds and deploys just as described above. The build server will restore the referenced nuget packages, including the updated microsite package, from Nuget.org.

Todo: The Microsite repo will contain host website for local dev. When it is built, it needs to publish a new version of the package to nuget.org. (Using the build number.)

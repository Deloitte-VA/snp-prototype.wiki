#Controller for Assertion Objects
##Steps:
1. In the HTML header, specify `Content-Type = application/json`

2. Connect to the path. For the URL below, the following are variables [server], [port], and [id]

Template    http://`server`:`port`/snp-prototype/assertion/`id`

Example    http://`localhost`:`8080`/snp-prototype/assertion/`304976749`

3. Inject the controller Assertion objects from repository

4. Return the Assertion for the respective <code>id</code>

5. Then, get the [id]

#Controller for Encounter Objects
##Steps:

1. The steps are the same as the Assertion Objects; however, the URL would be (with the same variables: [server], [port], and [id]):

http://`server`:`port`/snp-prototype/encounter/`id`

#Controller for XML Uploads of LEGO Data
##Steps:

1. 

http://`server`:`port`/snp-prototype/lego/`id`

#Controller for Patient Objects
##Steps:

1. 

http://`server`:`port`/snp-prototype/patient/`id`

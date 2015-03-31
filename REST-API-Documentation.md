##Controller for Assertion Objects
###Steps:
1. In the HTML header, specify `Content-Type = application/json`

2. Connect to the path. For the URL below, the following are variables [server], [port], and [id]

Template    http://`server`:`port`/snp-prototype/assertion/`id`

Example    http://`localhost`:`8080`/snp-prototype/assertion/`304976749`

3. Inject the controller Assertion Objects from repository

4. Return the Assertion for the respective <code>id</code>

5. Then, get the assertion

##Controller for Encounter Objects
###Steps:

1. The steps are the same as the Assertion Objects; however, the URL would be (with the same variables: [server], [port], and [id]):

Template    http://`server`:`port`/snp-prototype/encounter/`id`

2. Inject the controller Encounter Objects from repository

3. Return the Encounter for the respective <code>id</code>

4. Then, get the encounter


##Controller for XML Uploads of LEGO Data
###Steps:

1. Connect to path, with the following URL:

Template    http://`server`:`port`/snp-prototype/lego/`id`

2. Inject the controller configuration Objects from repository

3. Return the String that will be returned as an application/XML response for the respective 

4. Then, get the LEGO

#Controller for Patient Objects
##Steps:

1. 

http://`server`:`port`/snp-prototype/patient/`id`

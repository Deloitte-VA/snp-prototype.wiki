##Controller for Assertion Objects
###Steps:
1. In the HTML header, specify `Content-Type = application/json`

2. Connect to the system, by using the URL below, the following are variables [server], [port], and [id] = id of the assertion (pces):

_Template_:    http://`server`:`port`/snp-prototype/**assertion**/`id`

_Example_:    http:/ /192.168.59.102:8080/snp-prototype/assertion/3049767496   

**Expected Results for Assertion Controller**:

##Controller for Encounter Objects
###Steps:

1. Specify the HTML header: `Content-Type = application/json`

2. Similar to the Assertion Objects connection step, connect to system via URL shown below (with the same variables: [server], [port], and [id] = id of the encounter):

_Template_:    http://`server`:`port`/snp-prototype/**encounter**/`id`

**Expected Results for Encounter Controller**: 

##Controller for XML Uploads of LEGO Data
###Steps:

1. Specify the HTML header: `Content-Type = application/json`

2. Connect to the system, with the following URLs:

_Template_:    http://`server`:`port`/snp-prototype/**lego**/`id`

_Template_:    http://`server`:`port`/snp-prototype/**upload**/`id`

**Expected Results for XML Uploads of LEGO Controller**:

##Controller for Patient Objects
###Steps:

1. Specify the HTML header: `Content-Type = application/json`

2. Connect to the system, with the following URL:

_Template_:   http://`server`:`port`/snp-prototype/**patient**/`id`

**Expected Results for Patient Controller**:

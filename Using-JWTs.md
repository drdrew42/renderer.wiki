### Requests via JWT (problemJWT)

* The `problemJWT` request parameter delivers a payload with the 'usual' key-value pairs that are normally sent as POST/query params. 
* The `problemJWT` must be encrypted with the same secret provided in render_app.conf (`problemJWTsecret`). 
* Any concurrent POST/query params will be replaced by the values from the JWT. 

### Responses via JWT (answerJWT)

* A `problemJWT` may provide a `JWTanswerURL` parameter (this parameter is discarded if provided outside of a JWT). 
* `JWTanswerURL` must be an absolute URL, and it specifies the address to which the `answerJWT` will be sent after the render has completed. 
* The delivery of the `answerJWT` happens in parallel to the 'rendered problem' response to the original requestor. 
* The `answerJWT` is encoded by a secret (`sessionJWTsecret`) that is internal to the renderer, through it could be configured to be identical to the problemJWT secret.
* The `answerJWT` contains the `problemJWT` in its payload -- ensuring the security of the problem parameters throughout the student's interaction with the problem.

### Role of JWTs in CMS Architecture

* The purpose of the `answerJWT` is to store 'session' data for the user's interaction (number of correct/incorrect attempts, problem status, contents of each answer field for 'stickiness', etc) with the individual problem requested in the `problemJWT`.
* The `answerJWT` is sent to the `JWTanswerURL` (somewhere on the CMS backend), so that the CMS can ensure that the student 'picks up where they left off'. 
* If the CMS is *not* playing man-in-the-middle (MITM), then the `answerJWT` securely delivers the problem status to the CMS in order to track the user's progress/status for the problem in question. 
* If the CMS *is* operating as MITM, then it can simply use the 'rendered problem' response and the results data contained within. 

In short, MITM architecture does not require the CMS to decode the `answerJWT`; but otherwise, the CMS must know the `sessionJWTsecret` in order to record student interactions.

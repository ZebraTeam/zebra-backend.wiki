# Any Asked Quesions

### How we split classes into modules?
#### Domain
All classes responsible for specific domain is grouped in one directory. E.g. for *contest* there is package `contest` containing model, repositories, services, dto, rest services.

#### Responsibility
Create top level packages like `model`, `repository`, `services` and inside do some kind of split based on domain.

#### Answer

### How we store classes inside module?
Depending on answer in previous question there are different possibilities.

Generally there are two options:
* typical java split - by package
* "kotlin" way - one file containing multiple classes with proper file name
* some king of mix of above approaches

#### Answer

### How we deal with contest types - inheritance vs composition - in entities, DTO, and REST API?
I will start with example:

We have entity classes - AbstractContest with two implementation:
* IndividualContest
* TeamContest

Then there are problems with REST services. First thing (and easier one) is returning List of all contest. We can create either structure of DTO similar to entities or create one DTO with filed with details for specific contest.

Second more interesting issue is `write` REST methods. We cannot just take one DTO for both types (well there are different _hacks_ we can use) and have one parameter. Probably the answer would be creating additional PUT/POST methods specific for those classes. Eg. 
* GET /contest/
* GET /contest/{id}/
* POST /contest/individial/
* POST /contest/team/
* PUT /contest/individial/
* PUT /contest/team/
* DELETE /contest/{id}/

#### Answer
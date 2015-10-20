- 어떤 기능이 있으면 좋을까?
	- 넥스트에서 진행되고 있는 모든 프로젝트의 진행 상황을 한 눈에 볼 수 있는 대시보드 기능
		- 사용하는 언어 별 라인 수 
		- 통합 라인 수 
		- 커밋 횟수
	- 대시보드에 대해 반응을 할 수 있는 기능
		- 댓글 달기
		- 좋아요 누르기
		- 찔러보기
	- 대시보드 결과를 이용하여 재미있게 보여주기 
		- 넥스트 영토 점령
		- 커밋왕
		- 올빼미

- Dashboard 예제 마음에 드는 거 가져오기 
	![](http://www.cyfe.com/images/dashboard-social.png)
	![](https://communities.sas.com/legacyfs/online/10939_dashboard.jpg)
	![](http://www.sgacorp.kr/files/bbs/web/Dashboard1.jpg)
	![](http://allegro.tech/tipboard/img/example-dashboards/Dashboard3.png)
	![](https://raw.githubusercontent.com/kbastani/meetup-analytics/master/docs/images/Meetup%20Analytics%20Dashboard%20-%20Screen.png)

- framework와 설계적인 구상 해오기
	- 예를 들면, DB쓸지 안쓸지 등
	- reactjs, express 쓰면 좋겠다.
	- db가 없다는 건, 실시간으로 데이터를 받아오기 때문에?
	- 사용자 반응을 넣어도 DB 없을 수 있나? - angular로 하면 가능할 것 같기도 하고...나는 감이 잘 안옴

- github API에 어떤 것들이 있는지 살펴보기
	- https://developer.github.com/v3/
	- Activity 
		- events
			- public events
			- repository events
			- issue events for a repository
			- public events for a network of repositories
			- public events for an organization
			- events that a user has received
			- public events that a user has received
			- events performed by a user
			- public events performed by a user
			- events for an organization
		- feeds
			- Timeline: The GitHub global public timeline
			- User: The public timeline for any user, using URI template
			- Current user public: The public timeline for the authenticated user
			- Current user: The private timeline for the authenticated user
			- Current user actor: The private timeline for activity created by the authenticated user
			- Current user organizations: The private timeline for the organizations the authenticated user is a member of.
		- notifications
		- starring
		- watching

- data visualization library에는 어떤 것들이 있는지 살펴보기
	- Dygraphs.js : [DEMO](http://dygraphs.com/gallery/#g/resize)
	- D3.js : [DEMO](http://wimbledon.prcweb.co.uk/matchtree.html)
	- ### InfoVis: [DEMO](https://www.whitehouse.gov/interactive-budget)
	- The Google Visualization API
	- ### Springy.js : [DEMO](http://getspringy.com/demo.html)
	- polymaps.js : [DEMO](http://polymaps.org/ex/unemployment.html)
	- dimple : [DEMO](http://dimplejs.org/examples_index.html)
	- ### Sigma.js : [DEMO](http://moebio.com/datavisnetwork/)
	- ### raphael.js : [DEMO](http://raphaeljs.com/pie.html)
	- gRaphaël 
	- leaflet : [DEMO](http://codepen.io/leemark/pen/vcbuf)
	- ember charts : [DEMO](http://addepar.github.io/ember-charts/#/ember-charts/time_series)

	- 출처 : [LINK](http://www.sitepoint.com/twelve-javascript-libraries-data-visualization/)
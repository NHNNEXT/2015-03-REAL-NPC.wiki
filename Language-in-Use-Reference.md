https://developer.github.com/v3/repos/#list-languages

List languages

List languages for the specified repository. The value on the right of a language is the number of bytes of code written in that language.

GET /repos/:owner/:repo/languages
Response

Status: 200 OK
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
{
  "C": 78769,
  "Python": 7769
}

각 팀의 주력 언어

넥스트에서 현재 쓰이는 모든 언어

각 팀마다 쓰는 언어
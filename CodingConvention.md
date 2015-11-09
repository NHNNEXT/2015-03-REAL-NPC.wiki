```
function foo(x, y, z) {
    bar(1, b);
    var i = 0;
    var x = {0: "zero", 1: "one"};
    var a = [0, 1, 2];
    var foo = function() {
    }
    if (!i > 10) {
        for (var j = 0; j < 10; j++) {
            switch (j) {
                case 0:
                    value = "zero";
                    break;
                case 1:
                    value = "one";
                    break;
            }
            var c = (j > 5) ? "GT 5" : "LE 5";
        }
    } else {
        var j = 0;
        try {
            while (j < 10) {
                if (i == j || j > 5) {
                    a[j] = i + j * 12;
                }
                i = (j << 2) & 4;
                j++;
            }
            do {
                j--;
            } while (j > 0)
        } catch (e) {
            alert("Failure: " + e.message);
        } finally {
            reset(a, i);
        }
    }
}
```

== Spaces ==
* 함수 이름 뒤의 `(`는 붙여쓰기
* 제어문 뒤의 `(`는 띄어쓰기
* `)` 다음의 `{`는 띄어쓰기
* 단항 연산자 외의 연산자는 앞 뒤로 띄어쓰기
* `;`, `,` 뒤에는 띄어쓰기

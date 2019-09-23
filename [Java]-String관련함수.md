# String 관련 함수, 문자열 <-> 숫자, split
### Integer.parseInt()
문자열을 숫자로 바꿀때
```        //String -> int 로 변환
        String str1="123";
        int num1=Integer.parseInt(str1);
```

### Integer.toString()
숫자를 문자열로 바꿀때
```        //int -> String 로 변환
        int num2=123;
        String str2=Integer.toString(num2);
```

###  split("");
"속" 문자를 기준으로 분할 후 배열에 저장
```        // 특수문자 분할
        String str3="1,2,3,4,5,6";
        String[] result = str3.split(",");
        for(int i=0; i<result.length;i++)
            System.out.println(result[i]);
```
> split 으로 나눈 문자를 하나씩 받고 싶을때
```
s=str.split(",")[0]; //분할된 부분중 0번째를 변수 s에 저장
```
* 해당 연습 문제 : 백준 10953 https://www.acmicpc.net/problem/10953
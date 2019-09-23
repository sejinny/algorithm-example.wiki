동일한 자료형으로 선언된 데이터 공간을 메모리 상에 연속적으로 나열하여 데이터 관리의 효율성을 높이는 것
배열은 같은 타입의 데이터를 연속된 공간에 나열시키고 각 데이터에 인덱스(index)를 부여해 놓은 자료구조
1차원 ~ 다차원 배열 존재
# ArrayWiki
> 1차원 배열
```
package wiki;

public class ArrayWiki {
    public static void main(String[] args)
    {   int n=5;
        //참조 변수 선언
        int[] arr1;
        double arr2[]; //둘다 가능 but  JAVA에서는 arr1 형태 권장

        //배열 인스턴스 생성
        arr1=new int[3];
        arr2=new double[n]; //변수로 인스턴스 생성 가능 C언어와의 차이

        //참조변수 선언과 동시에 배열 생성
        int[] arr3 = new int[3];

        //배열의 생성과 동시에 초기화
        int[] arr4 = new int[] {1,2,3}; 

        //배열의 길이 수정가능
        System.out.println("배열 arr1의 길이: "+arr3.length);
        arr3 = new int[10];
        System.out.println("배열 arr1의 길이: "+arr3.length);

        //index접근 초기화
        arr1[0]=1;
        System.out.println("arr1[0]= "+arr1[0]+"  arr1[1]="+arr1[1]); //값을 할당하지 않았다면 0

        //for문 이용한 초기화
        for (int i =0; i<arr3.length; i++){
            arr3[i]=i;
            System.out.print(arr3[i]);
        }
        System.out.println();
        System.out.println(arr3); //참조 변수는 주소값이 저장되어있음

    }
}

```
# TwoDimWiki
> 다차원 배열 

2차원 배열: 1차원이 선이라면, 2차원은 면의 개념
int [행][열] //[세로길이][가로길이]
1차원배열과 length에서 차이가 난다
int [][] arr= new int[3][4];

arr[0] // 첫번째 행을 참조하는 변수 
arr[0].length //첫번째 행인 일차원 배열을 참조하여 첫번째 행의 배열의 길이를 알려준다

arr[1] = new int[7]; //두번째 줄의 배열을 교체하는 문장
arr[1].length가 4에서 7로 바뀜

2차원 배열의 초기화
int[][] arr={
{1},
{2, 3},
{4, 5, 6}
}
=> 1 0 0         1
   2 3 0         2 3
   4 5 6 이 아닌 4 5 6 의 형태로 저장된다.
```package wiki;

public class TwoDimWiki {
    public static void main(String[] args){
        int [][] arr = new int [3][4];
        int num =1;

        for(int i=0; i<3; i++){
            for(int j=0; j<4; j++){
                arr[i][j] = num;
                num++;
            }
        }

        for(int i=0; i<3;i++){
            for(int j=0;j<4;j++){
                System.out.print(arr[i][j]+"\t");
            }
            System.out.println();
        }
    }
}
```
# Wikiwiki
> 객체배열

객체에대한 레퍼런스를 배열로 받는것

```
package wiki;

class Wikiwiki{
    private String contents;
    private int wikinum;
    Wikiwiki(int num, String con){
        contents = con;
        wikinum = num;
    }
    public int getWikinum(){
        return wikinum;
    }
    public String toString(){
        return contents;
    }
}

public class ClassArratWiki {
    public static void main(String[] args){
        Wikiwiki[] wikis = new Wikiwiki[3];
        wikis[0]=new Wikiwiki(12, "Wi");
        wikis[1]=new Wikiwiki(10, "ki");
        wikis[2]=new Wikiwiki(7, "s");
        //enhance for문
        for (Wikiwiki e: wikis){
            if(e.getWikinum()==12)
                System.out.println(e);
        }
    }
}
``` 



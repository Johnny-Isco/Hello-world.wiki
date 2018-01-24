## 제목

여기는 본문

* 리스트1
* 리스트2

> 인용구 입니다.


``
public class Q3 {

	public int[] solution(int[][] v) {
		int[] answer = new int[2];
		
		answer[0] = v[0][0] ^ v[1][0] ^ v[2][0];
		answer[1] = v[0][1] ^ v[1][1] ^ v[2][1];
		
		System.out.println(answer[0]);
		System.out.println(answer[1]);
		
		return answer;
	}
	
	public static void main (String[] args) {
		Q3 q = new Q3();
		
		int[][] v = {{1,1}, {2,2}, {1,2}};
		
		q.solution(v);
	}
}

``
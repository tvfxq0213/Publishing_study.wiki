### CSS **transform** 속성으로 요소에 회전, 크기 조절, 기울이기, 이동 효과를 부여할 수 있습니다. transform은 CSS 시각적 서식 모델의 좌표 공간을 변경합니다.

ie10 이하에선 거의 작동 안한다고 보면됨

`/* 키워드 값 */`
`transform: none;`

`/* 함수 값 */`
`transform: matrix(1.0, 2.0, 3.0, 4.0, 5.0, 6.0);/* 2d변형 */`
`transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); /* 3d 변형 */`
`transform: perspective(17px); /* 3d 사용할 때 투영점(원근감을 주는 초점)  지정 */`
`transform: rotate(0.5turn); /* 회전*/`
`transform: rotate3d(1, 2.0, 3.0, 10deg);`
`transform: rotateX(10deg);`
`transform: rotateY(10deg);`
`transform: rotateZ(10deg);`
`transform: translate(12px, 50%); /* 요소의 표시 위치 이동 */`
`transform: translate3d(12px, 50%, 3em);`
`transform: translateX(2em);`
`transform: translateY(3in);`
`transform: translateZ(2px);`
`transform: scale(2, 0.5); /* 요소의 확대, 축소 */`
`transform: scale3d(2.5, 1.2, 0.3);`
`transform: scaleX(2);`
`transform: scaleY(0.5);`
`transform: scaleZ(0.3);`
`transform: skew(30deg, 20deg);/* 기울기 비틀기 */`
`transform: skewX(30deg);`
`transform: skewY(1.07rad);`

`/* 다중 함수 값 */`
`transform: translateX(10px) rotate(10deg) translateY(5px);`
`transform: perspective(500px) translate(10px, 0, 20px) rotateY(3deg);`

`/* 전역 값 */`
`transform: inherit;`
`transform: initial;`
`transform: unset;`




ex)
` <style>
        .box-container {
            display: flex;
        }
        .box {
            width: 100px;
            height: 100px;
            border: 2px solid black;
            background: rgba(255, 255, 0, 0.7);
        }
        .box:hover {
            transform: scale(2) rotate(15deg);
            /* transform: skewY(-30deg); */
            /* transform: translate(30px, 10px); */
            /* transform: translateY(-30px); */
            /* transform: scale(1.5); */
            /* transform-origin: right bottom ; */
            transform-origin: 100% 100%; /*기준점*/
        }
    </style>`
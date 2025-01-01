## Git-Flow
Git Flow는 Vincent Driessen이 제안한 Git 기반의 코드 브랜칭 전략 중 하나로, 큰 프로젝트에서 효과적인 협업 및 버전 관리를 위한 모델이다.

![](https://velog.velcdn.com/images/sunny_kim/post/21c96f83-9caa-48bb-bbcf-ae7dc9a29953/image.png)


### Git Flow의 5가지 브랜치
- **master:** 제품의 안정된 버전을 나타내는 브랜치. 배포 가능한 코드만을 유지.
- **develop:** 개발 중인 코드를 통합하는 브랜치. 새로운 기능이나 버그 수정이 포함된다.
- **feature/기능:** 새로운 기능을 개발하는 데 사용되는 브랜치. 각 기능은 개별 브랜치에서 개발되고 테스트된 후 develop 브랜치로 병합.
- **release :** 배포를 준비하는 데 사용되는 브랜치. QA 및 테스트를 수행하고 마지막 버그 수정을 추가한 후 master와 develop으로 병합.
- **hotfix :** master에서 발생한 버그를 수정하는 데 사용되는 브랜치. 수정 후 master와 develop으로 병합.


>master와 develop가 중요한 매인 브랜치이고 나머지는 필요에 의해서 운영하는 브랜치이다.

<br>

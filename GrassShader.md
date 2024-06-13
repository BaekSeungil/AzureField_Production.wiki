
# 프리뷰
![image](https://github.com/MrBadToast/AzureField_Production/assets/19338839/7135f2a3-fcdf-44fd-aa7c-bf60ca28348c)


예제 파일은 여기에 존재합니다.

![image](https://github.com/MrBadToast/AzureField_Production/assets/19338839/44b27754-70f3-4f57-913e-a0c6133c8676)

# 파라메터 설명

![image](https://github.com/ashuatz/CK_GGE_Final/assets/19338839/51052e6e-f6a9-4114-827f-255c49ad3b51)

## 블레이드 셋팅
![image](https://github.com/MrBadToast/AzureField_Production/assets/19338839/4b8a06a4-c2c4-4f23-bf19-4eef60ac3cab)

풀 한올 한올에 대한 설정입니다.

베이스컬러는 땅과 가까운 색상,

팁컬러는 끝에 가까운 색상입니다.

길이와 두께, 얼마나꺾이는지, 얼마나 앞으로 향하는지를 결정합니다.


현재 풀의 형태는 

![image](https://github.com/MrBadToast/AzureField_Production/assets/19338839/ec270bc8-e989-40a6-926b-0465b2706e74)

의 그래프를 사용하고 있으며, 조정하면 다음과 같습니다.

![image](https://github.com/MrBadToast/AzureField_Production/assets/19338839/3d05a0c4-0ef7-4281-89ec-eb3aeab7e95c)

식은

$$ y=((x/13.6)-(x/13.6-0.3)^{4}-0.1)*5.3+1/(((x/13.6)-(x/13.6-0.3)^{4}-0.1)*5.3) $$ 

를 근사(approx)하여 

$$ ((temp * 1.247993 - 0.101306) - (temp * 1.247993 - 0.401306)^4 - 0.1) * 0.2 * width $$

입니다.

즉 식만 나타낼 수 있다면, 풀의 형태를 변형할 수 있습니다.

## 표시 텍스처 (Grass Visibility)
![image](https://github.com/MrBadToast/AzureField_Production/assets/19338839/ec8def08-db6f-4384-a05e-4ce17a8c626a)

UV맵을 기준으로 텍스처를 통해 생성을 제한합니다.

또한 R,G,B 채널 각각 표시여부,높이제한,꺾임정도를 담당합니다.

상호작용을 위해 렌더텍스처를 사용하며,

일반적으로 사용할때는 Jisang 하위 터레인 폴더에 있는 추출맵을 일반적으로/변경하여 사용하면 됩니다.

타일링은 1,1이 원칙입니다.

## 테셀레이션(Tessellation)
![image](https://github.com/MrBadToast/AzureField_Production/assets/19338839/4d38efbf-ecc2-4786-9342-0a31fa6c6687)

현재 카메라 위치를 기준으로 생성수에 대한 테셀레이션 LOD가 들어가있습니다(얼마나 적게/많이 생성할지)

그걸 조정하는 파라메터입니다.

## 윈드
일반적인 윈드입니다.

# 알려진 문제

터레인 메쉬와 함께 사용시 배칭이 되지 않습니다.
현재 확인중에 있습니다.

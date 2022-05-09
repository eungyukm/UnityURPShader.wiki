```
#ifndef MYCUSTOM_HLSL
#define MYCUSTOM_HLSL

void MyFnc_float(out float3 Out)
{
    Out = float3(1, 0, 0);
}

void Val_float(out float3 Out)
{
    Out = float3(0,1,0);
}

void MyRoll_float(out float3 Out)
{
    Out = float3(0,0, 1);
}
#endif

```    

01. _floa를 붙여야 함

Reference
=============    
<https://www.youtube.com/watch?v=Sp0sdjo9hds>
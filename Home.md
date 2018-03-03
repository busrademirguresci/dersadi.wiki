Welcome to the dersadi wiki!
#a=gelir,b=finansmanGeliri,c=pazarGeliri,d=kiraGeliri
def f(b,c,d):
    a=b+c+d
    return a
    
#x=gider,y=ucret,z=finansmanGideri,t=pazarGideri,w=kiraGideri,q=muhasebeGideri
def f(y,z,t,w,q):
    x=y+z+t+w+q
    return x
#hesaplanan a= toplam giderler x=toplam gelirlerdir
a=int(input('gelirler toplamını giriniz:'))
x=int(input('giderler toplamını giriniz:'))
z=a-x
if x==1000:
    print('kar durumunuz henüz yeterli düzeyde değildir.')
elif z>1000:
    print('kar elde etmiş durumdasınız.')
else:
    print('bir kar elde edemiyorsunuz. ')

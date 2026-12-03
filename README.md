# JoyceZhao01.github.io
For Seikin, from Joyce

import math
import random
import pygame

# Customize these settings
WIDTH, HEIGHT = 1100, 800
MESSAGE = 'Merry Christmas, Seikin'
SUBTITLE = 'Lets spend every Christmas together, Te Amo'
PARTICLES = 9500
FPS = 60

pygame.init()
screen = pygame.display.set_mode((WIDTH, HEIGHT), pygame.RESIZABLE)
pygame.display.set_caption('A Christmas Dream')
clock = pygame.time.Clock()
rng = random.Random(2026)
TAU = math.tau

def glow(radius, color):
    s = pygame.Surface((radius*2+1, radius*2+1), pygame.SRCALPHA)
    for r in range(radius, 0, -1):
        a = int(100 * (1-r/(radius+1))**2)
        pygame.draw.circle(s, (*color, a), (radius,radius), r)
    return s

palette = [(155,195,255),(210,230,255),(255,247,216),(110,155,225)]
halos = [glow(7,c) for c in palette]
star_glow = glow(65,(255,239,190))
# A fixed cloud of points on layered conical branches.
points = []
for _ in range(PARTICLES):
    h = rng.random()**0.8
    angle = rng.uniform(0,TAU)
    branch = 0.78 + 0.22*((h*12)%1)
    r = h*branch*(0.40+0.60*rng.random()**0.4)
    points.append((h,angle,r,rng.randrange(4),rng.uniform(0,TAU),rng.random()))

snow = [[rng.random(),rng.random(),rng.uniform(.018,.085),rng.choice([1,1,1,2])] for _ in range(220)]
stars = [(rng.random(),rng.random(),rng.randrange(25,140)) for _ in range(350)]
fireworks=[]
next_firework=0

def burst():
    x=rng.choice([rng.uniform(.08,.28),rng.uniform(.72,.92)])
    y=rng.uniform(.17,.43)
    col=rng.choice([(160,215,255),(255,222,150),(130,205,190),(195,180,255)])
    sparks=[]
    for _ in range(150):
        a=rng.uniform(0,TAU); v=rng.uniform(.035,.16)
        sparks.append((math.cos(a)*v,math.sin(a)*v))
    fireworks.append([x,y,col,sparks,0.0])

def background(w,h):
    s=pygame.Surface((w,h))
    for y in range(h):
        q=y/h
        pygame.draw.line(s,(int(3+5*q),int(8+13*q),int(22+15*q)),(0,y),(w,y))
    # Soft teal aurora in the upper corners.
    aur=pygame.Surface((w,h),pygame.SRCALPHA)
    for x in (int(w*.12),int(w*.88)):
        for r in range(int(w*.3),0,-5):
            pygame.draw.ellipse(aur,(8,100,95,max(1,int(15*(1-r/(w*.3))))),(x-r,20-r//3,2*r,max(1,r//2)))
    s.blit(aur,(0,0))
    for x,y,b in stars:
        pygame.draw.circle(s,(b//2,b*3//4,b),(int(x*w),int(y*h*.82)),1)
    return s

bg=background(WIDTH,HEIGHT)
font_names=['Snell Roundhand','Apple Chancery','Segoe Script','Brush Script MT','Georgia']
font_path=next((p for n in font_names if (p:=pygame.font.match_font(n))),None)

def draw_text(font, text, color, center):
    # Use a color-keyed opaque surface instead of per-pixel alpha text.
    # This avoids relying on alpha blending for font rendering.
    if not text:
        return
    label = font.render(text, False, color, (0, 0, 0)).convert()
    label.set_colorkey((0, 0, 0))
    screen.blit(label, label.get_rect(center=center))


t=0
running=True
while running:
    dt=min(clock.tick(FPS)/1000,.05); t+=dt
    for event in pygame.event.get():
        if event.type==pygame.QUIT or (event.type==pygame.KEYDOWN and event.key==pygame.K_ESCAPE):
            running=False
        elif event.type==pygame.VIDEORESIZE:
            WIDTH,HEIGHT=max(400,event.w),max(350,event.h)
            screen=pygame.display.set_mode((WIDTH,HEIGHT),pygame.RESIZABLE)
            bg=background(WIDTH,HEIGHT)
    w,h=screen.get_size(); cx=w/2; top=h*.16; tree_h=h*.60; base=top+tree_h; radius=min(w*.24,h*.29)
    screen.blit(bg,(0,0))
    if t>=next_firework:
        burst(); next_firework=t+rng.uniform(.7,1.5)
    for f in fireworks[:]:
        f[4]+=dt; x,y,col,sparks,age=f
        if age>2.8:
            fireworks.remove(f); continue
        fade=max(0,1-age/2.8)**1.7
        c=tuple(int(k*fade) for k in col)
        for vx,vy in sparks:
            def pos(a): return (int(w*(x+vx*a)),int(h*(y+vy*a+.025*a*a)))
            pygame.draw.aaline(screen,c,pos(max(0,age-.09)),pos(age))
    for s in snow:
        s[1]+=s[2]*dt; s[0]+=.004*math.sin(t+s[1]*12)*dt
        if s[1]>1: s[1]=0; s[0]=rng.random()
        pygame.draw.circle(screen,(130,160,190) if s[3]==1 else (205,225,245),(int(s[0]*w),int(s[1]*h)),s[3])
    def project(height,angle,r):
        a=angle+t*.32; z=math.sin(a)*r
        return (int(cx+math.cos(a)*r*radius),int(top+height*tree_h+z*radius*.17),z)
    # Ground reflection, drawn before the tree.
    reflection=pygame.Surface((w,h),pygame.SRCALPHA)
    for i in range(0,len(points),4):
        hh,a,r,k,phase,size=points[i]; x,y,z=project(hh,a,r)
        yy=int(base+(base-y)*.22)
        if yy<h:
            pygame.draw.circle(reflection,(*palette[k],int(18*hh)),(x,yy),1)
    screen.blit(reflection,(0,0))
    for hh,a,r,k,phase,size in points:
        x,y,z=project(hh,a,r)
        pulse=.45+.55*(.5+.5*math.sin(t*2.5+phase))
        light=pulse*(.65+.35*(z+1)/2)
        c=tuple(int(v*light) for v in palette[k])
        if size>.986:
            screen.blit(halos[k],(x-7,y-7))
            pygame.draw.circle(screen,c,(x,y),2)
        else:
            pygame.draw.circle(screen,c,(x,y),1)
    # Two luminous helices around the conical tree.
    for offset in (0,math.pi):
        prev=None
        for i in range(850):
            hh=i/849; a=hh*TAU*6.5+offset; x,y,z=project(hh,a,hh*1.04)
            c=(220,208,165) if z>=0 else (93,100,117)
            if prev: pygame.draw.aaline(screen,c,prev,(x,y))
            if i%31==0: screen.blit(halos[2],(x-7,y-7))
            prev=(x,y)
    sy=int(top-12); sx=int(cx)
    screen.blit(star_glow,(sx-65,sy-65))
    pulse=.85+.15*math.sin(t*2)
    for i in range(8):
        a=i*TAU/8+t*.08; length=(36 if i%2==0 else 18)*pulse
        pygame.draw.aaline(screen,(255,243,209),(sx,sy),(sx+math.cos(a)*length,sy+math.sin(a)*length))
    pygame.draw.circle(screen,(255,255,245),(sx,sy),5)
    font=pygame.font.Font(font_path,max(28,int(h*.073))); font.set_italic(True)
    small=pygame.font.Font(None,max(18,int(h*.029)))
    visible=MESSAGE[:min(len(MESSAGE),int(t*5))]
    draw_text(font, visible, (246,241,230), (int(cx),int(h*.89)))
    if t>len(MESSAGE)/5:
        draw_text(small, SUBTITLE, (170,194,220), (int(cx),int(h*.96)))
    pygame.display.flip()
pygame.quit()

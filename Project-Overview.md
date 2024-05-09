## Movie Guide Overview
### Main Page
This page is divided on 5 sections.
1. First section contains the name of the app.
2. Second section contains the swiper feature. There are 3 slides which shows unique movie poster. 


`
<swiper-container realIndex="0" [autoplay]="true" [loop]="true" [slidesPerView]="1">

            <swiper-slide>
              <div *ngIf="ShawsankPoster">
                <img id="posters" [src]="ShawsankPoster" alt="Movie Poster">
              </div>
            </swiper-slide>
            <swiper-slide>
              <div *ngIf="GodfatherPoster">
                <img id="posters" [src]="GodfatherPoster" alt="Movie Poster">
              </div>
            </swiper-slide>
            <swiper-slide>
              <div *ngIf="DarkKnightPoster">
                <img id="posters" [src]="DarkKnightPoster" alt="Movie Poster">
              </div>
            </swiper-slide>
          </swiper-container>
`

3. 
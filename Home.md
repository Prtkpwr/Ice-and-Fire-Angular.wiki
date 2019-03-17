Welcome to the Ice-and-Fire-Angular wiki!

How to add animations in the angular ?
* un-comment the line which says,
import 'web-animations-js';  // Run `npm install --save web-animations-js`.
* npm install --save web-animations-js
* import {transition,trigger,style,animate,state} from '@angular/animations';
*  providers: [GotService],
  animations:[
    trigger('listAnimation',[
      state('void',style({opacity:0})),
      transition(':enter,:leave',[
        animate(1000)
      ])
    ])
  ]

* [@listAnimation]="list.length" *ngFor="let x of list 


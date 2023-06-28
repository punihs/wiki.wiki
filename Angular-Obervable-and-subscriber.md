https://www.youtube.com/watch?v=V4iMyVnQPqM



 this.userdataService.getData.subscribe((x: any) => {
        console.log('punith', x);
 });


  getData = new Observable((observer) => {
    console.log('observer starts');
    let apiurl="https://www.example.com/api/countries";
      const p = this.http.get(apiurl).subscribe(x => {
        observer.next(x);
      });
  });


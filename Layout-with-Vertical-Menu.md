![](https://i.imgur.com/yDifESN.png)
```
<!-- body container 
  https://getbootstrap.com/docs/4.0/layout/overview/
  https://getbootstrap.com/docs/4.0/layout/grid/-->
<div class="container-fluid">
  <div class="row">
    <!-- left container 
      https://getbootstrap.com/docs/4.0/utilities/display/-->
    <div class="col-2 d-none d-sm-block" style="border: 1px solid red;">
      <!-- vertical navbar 
        https://getbootstrap.com/docs/4.0/components/navs/-->
      <ul class="nav flex-column">
        <li class="nav-item"><a href="#" class="nav-link active">Active</a></li>
        <li class="nav-item"><a href="#" class="nav-link">Link</a></li>
        <li class="nav-item"><a href="#" class="nav-link">Link</a></li>
        <li class="nav-item">
          <a href="#" class="nav-link disabled">Disabled</a>
        </li>
      </ul>
    </div>
    <!-- right container -->
    <div class="col" style="border: 1px solid blue;">
      <h4 class="bg-primary text-white text-center p-2">Adam's To Do List</h4>
      <!-- table/grid -->
      <div class="container-fluid p-4">
        <!-- headers -->
        <div class="row">
          <div class="col font-weight-bold">Task</div>
          <div class="col-2 font-weight-bold">Done</div>
        </div>
        <!-- rows -->
        <div class="row">
          <div class="col">Buy Flowers</div>
          <div class="col-2">false</div>
        </div>
        <div class="row">
          <div class="col">Get Shoes</div>
          <div class="col-2">false</div>
        </div>
        <div class="row">
          <div class="col">Collect Tickets</div>
          <div class="col-2">true</div>
        </div>
        <div class="row">
          <div class="col">Call Joe</div>
          <div class="col-2">false</div>
        </div>
      </div>
    </div>
  </div>
</div>
```


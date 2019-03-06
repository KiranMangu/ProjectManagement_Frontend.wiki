<div>
  <form>
    <mat-card>
      <table>
        <tr>
          <td>
            <mat-lable>Project: </mat-lable>
          </td>
          <td>
            <table>
              <tr>
                <td>
                  <mat-form-field>
                    <input matInput placeholder=''>
                  </mat-form-field>
                </td>
                <td>
                  <button mat-raised-button color='primary' class='btn'>Search</button>
                </td>
              </tr>
            </table>
          </td>
        </tr>
        <tr>
          <td>
            <mat-lable>Task: </mat-lable>
          </td>
          <td>
            <mat-form-field>
              <input matInput placeholder=''>
            </mat-form-field>
          </td>
        </tr>
        <tr>
          <td>
            <mat-lable></mat-lable>
          </td>
          <td>
            <mat-checkbox> Parent Task</mat-checkbox>
          </td>
        </tr>
        <tr>
          <td>
            <mat-lable>Priority: </mat-lable>
          </td>
          <td>
            <mat-silder [min]='min' [max]='max'></mat-silder>
          </td>
        </tr>
        <tr>
          <td>
            <mat-lable>Parent Task:</mat-lable>
          </td>
          <td>
            <tabel>
        <tr>
          <td>
            <mat-form-field>
              <input matInput placeholder=''>
            </mat-form-field>
          </td>
          <td> <button mat-raised-button color='primary' class='btn'>Search</button>
          </td>
        </tr>
        </tabel>
        </td>
        </tr>
        <tr>
          <td>
            <mat-lable>Start Date:</mat-lable>
          </td>
          <td>
            <tabel>
        <tr>
          <td>
            <mat-form-field>
              <input matInput [matDatepicker]="startDate" placeholder="Start Date" disabled>
              <mat-datepicker-toggle matSuffix [for]="startDate"></mat-datepicker-toggle>
              <mat-datepicker #startDate disabled="false"></mat-datepicker>
            </mat-form-field>
          </td>
          <td>
            <mat-form-field>
              <input matInput [matDatepicker]="endDate" placeholder="End Date" disabled>
              <mat-datepicker-toggle matSuffix [for]="endDate"></mat-datepicker-toggle>
              <mat-datepicker #endDate disabled="false"></mat-datepicker>
            </mat-form-field>
          </td>
        </tr>
        </tabel>
        </td>
        </tr>
        <tr>
          <td>
            <mat-lable>User: </mat-lable>
          </td>
          <td>
            <table>
              <tr>
                <td>
                  <mat-form-field>
                    <input matInput placeholder=''>
                  </mat-form-field>
                </td>
                <td>
                  <button mat-raised-button color='primary' class='btn'>Search</button>
                </td>
              </tr>
            </table>
          </td>
        </tr>
        <tr>
          <td>
          </td>
          <td>
              <button mat-raised-button color='primary' class='btn'>Add Task</button>
              <button mat-raised-button color='primary' class='btn'>Reset</button>
          </td>
        </tr>
      </table>
    </mat-card>
  </form>
</div>
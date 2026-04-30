```mermaid
classDiagram
    class Customer {
        - residentNo String
        - name String
        + registerCustomer(residentNo String, name String) boolean
        + updateCustomer(name String) boolean
        + deleteCustomer(residentNo String) boolean
        + searchCustomer(residentNo String) boolean
    }

    class House {
        - address String
        - housePrice double
        - hasLoan boolean
        + registerHouse(address String, housePrice double) boolean
        + updateHouse(housePrice double) boolean
        + deleteHouse(address String) boolean
        + searchHouse(address String) boolean
        + checkLoanStatus() boolean
        + checkHousePrice() boolean
    }

    class Loan {
        - loanId String
        - residentNo String
        - address String
        - loanAmount double
        - repaymentAmount double
        - loanDate int
        - dueDate int
        - repayDate int
        + issueLoan(residentNo String, address String, housePrice double, hasLoan boolean) double
        + repayLoan(loanId String, residentNo String, address String, repayDate int) double
        + checkOverdue(dueDate int, repayDate int) boolean
    }

    class LoanBoundaryJSP {
        <<Boundary>>
        + requestLoanUI() void
        + requestRepaymentUI() void
    }

    %% 연관 관계 (Association)
    Loan "0..*" --> "1" Customer : 고객정보 참조
    Loan "0..*" --> "1" House : 주택정보 참조

    %% 의존 관계 (Dependency)
    LoanBoundaryJSP ..> Customer : 의존
    LoanBoundaryJSP ..> House : 의존
    LoanBoundaryJSP ..> Loan : 의존
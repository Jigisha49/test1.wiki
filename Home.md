/*
 * Homework:	Create a Loan Amortization Schedule based on user input. Allow the user to enter a 
 * loan amount, number of years for the loan, and the annual interest rate. Refer to the steps for
 *  tips on how to create this program. You must use printf in
 *  this program. Be sure to submit your .java program and a print-screen of your test results 
  */

import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.text.DecimalFormat;


/**
 * Abstract: This is Test Practical - 1
 * @author JIGISHA PATEL
 * @since 2/8/2019
 */

public class Test_1_Practical {

	   	
	 public static void main(String[] args)
	  
	  {
		
		   // Declare Variables
		 
		  double LoanAmount, InterestRate, MonthlyInterestRate,Interest,UnpaidAmount, Installment, PrincipalAmount, TotalInterest = 0; 
		
		  int LoanYear, LoanYearMonth, Payment = 0, i;
		   
		  DecimalFormat twoDigits = new DecimalFormat(".00");		//format for the decimal
		  System.out.printf("\n"); 				// Blank line
		  
		  System.out.printf("JIGISHA PATEL - Loan Amortization Schedule"); 
			 System.out.printf("\n"); 		// Blank line
		  System.out.printf("Class - IT - 161 - 001 : 19/SP JAVA PROGRAMMING 1"); 
		  
		 System.out.printf("\n"); 				// Blank line
		 System.out.printf("\n"); 		// Blank line
		
		 System.out.print("Enter Loan Amount : $"); 	//Input of loan amount
		 LoanAmount  =  ReadDoubleFromUser();
		
		 System.out.print("Enter Number of Years :"); 	//Input of loan period
		 LoanYear =  ReadIntegerFromUser();
		 LoanYearMonth = LoanYear * 12;
		
		 System.out.print("Enter Annual Interest Rate: "); 	//Input of Interest rate
		
		 InterestRate = ReadDoubleFromUser();
	
		 // Calculate monthly interest rate by dividing the annual interest rate by 1200
		
		 MonthlyInterestRate = InterestRate /1200 ;  
		
		 
		 // Calculates the monthly Installment payment
		 // Calculate monthly payment = loan amount * monthly rate / ( 1 - 1 / Math.pow(1 + monthlyRate, years * 12))

		 Installment = LoanAmount  * MonthlyInterestRate / (1 - 1/Math.pow(1 + MonthlyInterestRate, LoanYearMonth));

		 
		 Interest = LoanAmount  *  MonthlyInterestRate;				//Interest paid for the current month
		 PrincipalAmount = Installment - Interest;					//monthly payment
		
		 System.out.printf("\n"); 				// Blank line
		 
		 System.out.printf("Monthly Payment : $"+ twoDigits.format(Interest+PrincipalAmount));		// every Monthly Payment
		 System.out.printf("\n"); 				// Blank line
		 
		 System.out.printf("Total Payment : $"+twoDigits.format((Interest+PrincipalAmount)*LoanYearMonth));		// total payment during loan period
		 
	
		 System.out.printf("\n"); 				// Blank line
		 
		 System.out.printf("\n"); 				// Blank line
		
		 System.out.printf("------------------------------------------------------------\n");

		 System.out.printf("No. of\t\tInterest\tPrincipal\tBalance\n");		//Output of table listing line 2
		 System.out.printf("Payment\t\tAmount\t\tAmount\t\tDue");	
		 
		 System.out.printf("\n"); 				// Blank line
		 System.out.printf("------------------------------------------------------------");
		 System.out.printf("\n"); 				// Blank line
			
		 for ( i = 1; i <= LoanYearMonth; i++ )							// for loop monthly calculation
		 {
			Payment++;													//number indication for payment made
			Interest = LoanAmount  *  MonthlyInterestRate;				//Interest paid for the current month
			
			PrincipalAmount = Installment - Interest;					//monthly payment
			
			UnpaidAmount = LoanAmount  - PrincipalAmount;				//balance amount to be paid
		
			
			System.out.printf ("" + Payment + "\t\t$" + twoDigits.format(Interest) + "\t\t$" + twoDigits.format(PrincipalAmount)+ "\t\t$" + twoDigits.format(UnpaidAmount));
			LoanAmount  = UnpaidAmount;									//current loan balance
			
			TotalInterest +=Interest;		// Calculate total interest
			System.out.printf("\n");
		 }
		
		 System.out.printf("------------------------------------------------------------");
		 System.out.printf("\n"); 				// Blank line
		 System.out.printf("Total Interest : $"+twoDigits.format(TotalInterest+LoanAmount));
		 System.out.printf("\n");				// Blank line
		 System.out.printf("------------------------------------------------------------");

	  }
	
	

	private static int ReadIntegerFromUser() {
		int intValue = 0;

		try
		{
			String strBuffer = "";	

			// Input stream
			BufferedReader burInput = new BufferedReader( new InputStreamReader( System.in ) ) ;

			// Read a line from the user
			strBuffer = burInput.readLine( );
			
			// Convert from string to integer
			intValue = Integer.parseInt( strBuffer );
		}
		catch( Exception excError )
		{
			System.out.printf( excError.toString( ) );
		}
		

		// Return integer value
		return intValue;
	}
	
	
	private static double ReadDoubleFromUser() {
		double dblValue = 0;

		try
		{
			String strBuffer = "";	

			// Input stream
			BufferedReader burInput = new BufferedReader( new InputStreamReader( System.in ) ) ;

			// Read a line from the user
			strBuffer = burInput.readLine( );
			
			// Convert from string to double
			dblValue = Double.parseDouble( strBuffer );
		}
		catch( Exception excError )
		{
			System.out.printf( excError.toString( ) );
		}
		

		// Return double value
		return dblValue;
	
	
	
	}



	

}





















